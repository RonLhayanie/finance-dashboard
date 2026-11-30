[README.md](https://github.com/user-attachments/files/35642334/README.md)
# finance-dashboard

A self-hosted personal finance dashboard for Israeli bank and credit card accounts. It pulls
transactions with [`israeli-bank-scrapers`](https://github.com/eshaham/israeli-bank-scrapers),
stores them in SQLite, categorises them, detects recurring subscriptions and unusual charges,
and exposes an LLM chat that answers questions about the data using read-only tools.

Multi-user, with email verification, a signup allowlist and per-user data isolation. It can run
locally or be deployed to Railway over HTTPS. The UI is in Hebrew, right-to-left.

## Security model

The application authenticates to real bank accounts, so credential handling is the part worth
reading first.

- **Bank credentials are entered at runtime** through the Accounts page. They are never in
  source, never in `.env`, and never written to disk in plaintext.
- **They are encrypted with AES-256-GCM** (`server/src/crypto/vault.js`) and stored in the
  `accounts` table as three columns: ciphertext, IV and auth tag. A fresh 12-byte IV is
  generated per encryption.
- **The master key lives only in the environment.** `MASTER_KEY` must be 64 hex characters
  (32 bytes). `vault.js` throws at module load if it is missing or the wrong length, so the
  server refuses to start rather than run without encryption.
- **Credentials are decrypted only in memory**, at the moment a sync runs, and handed straight
  to the scraper. The data export never includes them.
- **Dashboard passwords are hashed with scrypt** (N=16384, r=8, p=1) with a per-user random
  salt, and verified with `crypto.timingSafeEqual`.
- Every route under `/api` except `/api/health` and `/api/auth` requires a session cookie.

Sessions and accounts:

- **Session cookies** are `HttpOnly`, `SameSite=Strict`, and `Secure` in production. Tokens are
  32 random bytes with a 7-day lifetime.
- **Brute-force protection.** Five failed logins from one IP lock login for 15 minutes. Login,
  signup, resend-verification, forgot-password and reset-password are each also capped at 10
  requests per IP per 15 minutes.
- **Signup is restricted** to the addresses in `ALLOWED_SIGNUP_EMAILS`, and a new account must
  verify its email before it can log in.
- **Verification and reset tokens** are 32 random bytes. Only their SHA-256 hash is stored; each
  is single-use and expires (24 hours for verification, 60 minutes for password reset).
- **No account enumeration.** Forgot-password and resend-verification return the same response
  whether or not the address exists.
- **Session revocation.** A password reset signs out every session; a password change signs out
  every session except the current one.
- **Sensitive changes require the current password**: changing email or password, and deleting
  the account. A new email address must be verified again.
- **Per-user isolation.** Every query is scoped to the logged-in user. Another user's account or
  sync job returns 404, never 403, so ids in use are not confirmed. Chat tools always run with
  the authenticated user's id, whatever the model passes.
- **HTTP hardening.** A strict Content-Security-Policy, `X-Frame-Options: DENY`,
  `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, HSTS in production, and no
  `X-Powered-By` header. Error responses carry a fixed message; details stay in the server log.

Losing `MASTER_KEY` means the stored bank credentials cannot be decrypted and must be re-entered.
Back it up separately from the database.

## Architecture

```
client/          React 19 SPA (Vite, Tailwind 4, React Router 7, Recharts)
server/
  src/
    index.js         Express app; serves the API and the built client
    auth/            scrypt password hashing, in-memory sessions, cookie middleware
    crypto/vault.js  AES-256-GCM encrypt/decrypt
    db/              better-sqlite3 connection, schema, startup migrations, hashed tokens
    email/           verification and password reset emails via Resend
    routes/          Express routes
    sync/
      engine.js      sync job lifecycle and state machine
      scraper.js     israeli-bank-scrapers wrapper
      otpBridge.js   in-memory promise bridge for one-time passwords
      errorCodes.js  maps raw scraper errors to stable frontend codes
    analytics/       categorisation, AI categorisation, subscriptions, anomalies, insights
    ai/
      adapter.js     provider abstraction over Anthropic and Gemini
      tools.js       five read-only SQL-backed tools
      chat.js        tool-use loop
    scheduler.js     nightly cron sync
  scripts/         create-user.js
deploy/          Railway deployment notes and WAL-safe SQLite backup script
Dockerfile       container build with system Chrome for the scraper
```

The schema is applied on startup, and column additions to existing databases are migrated
automatically and idempotently.

### Sync and the OTP problem

A sync is a row in `sync_jobs` moving through `RUNNING`, optionally `NEEDS_OTP`, and ending at
`DONE` or `FAILED`. Only one non-terminal job per account may exist at a time; starting a second
raises a conflict.

Adding an account starts its first sync immediately, which doubles as validation of the
credentials. Each sync fetches the last 12 months of completed transactions. Duplicates are
prevented by a `UNIQUE(account_id, external_id)` constraint: the external id is the bank's own
transaction identifier when one is supplied, otherwise a SHA-256 hash of fields that stay stable
across re-syncs. Scraper failures are mapped to stable error codes that the UI shows as readable
messages.

The scraper library supports a one-time password callback, but the code would arrive later over
HTTP from the browser. `otpBridge.js` resolves this with a `Map` of pending promises: the sync
sets the job to `NEEDS_OTP` and awaits, the frontend polls every 3 seconds and opens a code
prompt, the user submits the code, and `submitOtp` resolves the waiting promise. There is a
180-second timeout, and `cancelOtp` rejects the wait if a stuck job is force-reset. The flow is
implemented end to end, from the engine to the prompt in the UI. `scraper.js` attaches the
callback only for providers whose library definition declares an OTP field, and none of the
currently wired providers do, so it is not triggered today.

Because the bridge lives in process memory, a server restart mid-sync leaves an orphaned
`RUNNING` row. `resetStuckJobs` marks those `FAILED` with a distinguishable message rather than
deleting them, preserving job history. It is available from the Accounts page.

### Analytics

Run automatically after every successful sync.

- **Categorisation** first applies keyword rules for common Israeli merchants and bank phrasing.
  Transactions left as `other` then go through an AI pass, in batches of 40 with a per-merchant
  cache, which prefers existing categories but can add new ones with a Hebrew label. The AI pass
  is best-effort and never fails a sync.
- **Subscription detection** normalises merchant names, requires at least three charges, amounts
  within 10% of the median, and gaps of 25-35 days (monthly) or 350-380 days (yearly). A
  subscription with no charge for 1.5 times its interval is marked cancelled.
- **Anomaly detection** flags transactions above `mean + 2.5 * stddev` within their category over
  a six-month window, skipping salary and transfers, and requiring at least five samples.
- **Insight**: after each sync a short AI-generated summary of recent spending is stored for the
  dashboard, also best-effort.

Credit card bill payments, internal transfers and transactions marked for review are excluded
from totals, so card spending is not counted twice. Any account can also be excluded from totals,
charts, AI answers and insights while it keeps syncing.

### AI chat

`adapter.js` normalises Anthropic and Gemini behind one `complete()` interface, using each
provider's real structured tool protocol rather than JSON stuffed into text turns. `chat.js` runs
the tool loop for at most ten iterations. Incoming messages are validated and capped to the last
40, and the system prompt requires every figure to come from tool results.

The five tools are read-only and parameterised. `groupBy` is validated against a whitelist and
mapped to a fixed SQL fragment, so no user or model input is ever concatenated into a query.

### Settings

Users can edit their profile, change email or password, download a full JSON export of their
data, and delete their account, which removes all of their accounts, transactions, subscriptions
and sync history.

## Setup

Requires Node.js 22.22.2 or later.

```bash
cd server && npm install
cd ../client && npm install
```

Create `server/.env` from the template:

```bash
cp server/.env.example server/.env
```

Generate a master key:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Create a user (the password must be at least 10 characters; users created this way are marked
email-verified):

```bash
cd server
node scripts/create-user.js <email> <password> [username]
```

Run in development (two terminals). The Vite dev server proxies `/api` to port 3001:

```bash
cd server && npm run dev     # http://localhost:3001
cd client && npm run dev     # http://localhost:5173
```

For production, build the client and let the server serve it:

```bash
cd client && npm run build
cd ../server && npm start
```

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `MASTER_KEY` | yes | 64 hex chars. Encrypts stored bank credentials |
| `DB_PATH` | yes | SQLite file path |
| `PORT` | no | Defaults to 3001 |
| `NODE_ENV` | in production | `production` enables the `Secure` cookie, HSTS and proxy trust |
| `TZ` | in production | `Asia/Jerusalem`, so month and day grouping follow Israel time |
| `ALLOWED_SIGNUP_EMAILS` | for signup | Comma-separated addresses allowed to sign up. Empty means nobody |
| `RESEND_API_KEY` | for email | Resend API key, used for verification and reset emails |
| `EMAIL_FROM` | for email | Sender address on a Resend-verified domain |
| `APP_URL` | for email | Public base URL used in email links |
| `LLM_PROVIDER` | for chat | `anthropic` or `gemini` |
| `LLM_API_KEY` | for chat | Provider API key |
| `LLM_MODEL` | no | Defaults per provider |
| `SYNC_CRON` | no | Defaults to `0 3 * * *`, Asia/Jerusalem |
| `ENABLE_SCHEDULER` | no | Set `true` to enable the nightly sync |

## Deployment

The app deploys to Railway as a single service with a volume for the SQLite file; see
`deploy/README.md` for the build/start commands, variables (including `TZ=Asia/Jerusalem`) and a
post-deploy checklist. A `Dockerfile` is also provided that builds the client and server and
installs system Chrome for the scraper. `deploy/backup.sh` uses `sqlite3 .backup` for a
consistent snapshot under WAL mode with 14-day retention.

## Known limitations

- Sessions are in-memory, so a server restart logs the user out.
- The OTP bridge is in-memory and does not survive a restart.
- `resetStuckJobs` cannot abort a scrape that is genuinely still in flight; the original run may
  still write a terminal status afterwards.
- Supported providers are limited to those wired in `scraper.js`: Leumi, Mizrahi, Hapoalim,
  Discount, Max, Isracard and Visa Cal.
