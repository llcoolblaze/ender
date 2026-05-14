# Forensic Patterns — Dink's grep library

Dink runs these against the codebase. Tune the `--include` flags to the project's actual file extensions.

## Common file-extension flags

For a TypeScript/JavaScript/Python project:
```
--include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py"
```

For Go, Rust, Java, Ruby, etc., swap accordingly.

## 1. Mock / stub / placeholder markers

```bash
grep -rni "TODO\|FIXME\|HACK\|XXX\|mock\|stub\|fixture\|dummy\|placeholder\|tempfix\|temp_\|^// remove\|^# remove" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" .
```

Classify each hit:
- **real** — a real comment about a real feature (e.g. "TODO: increase the retry count once we measure")
- **suspect** — a TODO that names an obvious gap (e.g. "TODO: wire this to the real API")
- **confirmed mock** — `const mockUsers = [...]`, `import { mockResponse } from './fixtures'`

## 2. Demo data artifacts

```bash
grep -rni "lorem\|ipsum\|john doe\|jane doe\|test@\|example\.com\|example\.org\|123-456\|password123\|test1234\|admin@admin\|FIXME_ME\|YOUR_API_KEY\|sk_test_\|pk_test_" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" --include="*.json" .
```

`sk_test_` and `pk_test_` are Stripe test keys — fine in dev but P0 if shipped.

## 3. Networking red flags

```bash
grep -rni "localhost\|127\.0\.0\.1\|0\.0\.0\.0\|http://" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" --include="*.env*" .
```

`http://` (not https) in production paths is a P1+ depending on context.

## 4. Hardcoded secrets

```bash
grep -rniE "api[_-]?key\s*[:=]\s*['\"][A-Za-z0-9_\-]{16,}|bearer\s+[A-Za-z0-9._\-]{20,}|secret\s*[:=]\s*['\"][A-Za-z0-9_\-]{16,}|password\s*[:=]\s*['\"][^'\"]{6,}" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" --include="*.env*" --include="*.yml" --include="*.yaml" .
```

Any match in source (not `.env` referenced via process.env / os.environ) is P0.

## 5. `.env` archaeology

```bash
# Are .env files tracked in git?
git ls-files | grep -E '^\.env($|\.[a-z]+$)'

# Are they in .gitignore?
cat .gitignore 2>/dev/null | grep -E '\.env'
```

`.env` in git = P0. `.env` not in `.gitignore` and no file but easy to commit = P1.

## 6. Suspicious "always succeeds" code

Look for and report:

- Functions that return `true` / `{ success: true }` / `200` without performing the work they're named for
- API handlers that return mock objects from in-memory arrays instead of querying the DB
- Authentication middleware that returns `next()` unconditionally or only checks for the presence of *any* header
- Payment handlers that don't reference the payment provider SDK
- Email-sending functions that `console.log` instead of calling the email provider
- File-upload handlers that return a fake URL without actually storing the file

Greps to seed the investigation:

```bash
# Functions returning success without effects
grep -rniE "return\s+\{\s*success:\s*true|return\s+true\s*;\s*//|return\s+200\b" \
  --include="*.ts" --include="*.js" --include="*.py" .

# Suspicious imports
grep -rniE "from\s+['\"].*/(mocks?|fixtures?|stubs?|fakes?|demo)/" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" .

# setTimeout faking async work
grep -rniE "setTimeout\(\s*(\(\)\s*=>|function)" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" .
```

For each candidate, open the file and read the surrounding 20 lines. Decide: real async vs. faked.

## 7. Hardcoded arrays in components

```bash
# Components that have data arrays inline instead of fetching
grep -rniE "const\s+(items|users|products|posts|listings|orders|messages|notifications)\s*=\s*\[" \
  --include="*.tsx" --include="*.jsx" .
```

Open each and verify: is this seed/static data appropriate (e.g. a constants file), or a UI component that should be hitting an API?

## 8. Commented-out API calls

```bash
grep -rniE "^\s*//\s*(fetch|axios|api\.|http\.|supabase)\." \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" .
```

If you find `// const data = await api.getUser(...)` followed by `const data = mockUser`, that's a confirmed mock (P0 in production paths).

## 9. SQL injection surface

```bash
grep -rniE "query\(\s*['\"`].*\$\{|raw\(\s*['\"`].*\$\{|execute\(\s*f['\"]" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" .
```

String-interpolated SQL is P0.

## 10. XSS surface

```bash
grep -rni "dangerouslySetInnerHTML\|innerHTML\s*=\|document\.write\|eval(" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" .
```

Every match warrants a manual read — is the input sanitized?

## 11. Auth enforcement: UI vs. server

For each protected feature, find both sides:

```bash
# UI guards (front-end checks)
grep -rniE "if\s*\(\s*!?(user|session|isAuthenticated|isLoggedIn)" \
  --include="*.tsx" --include="*.jsx" .

# Server guards (API/handler checks)
grep -rniE "(requireAuth|authMiddleware|verifyToken|auth\.uid\(\)|getServerSession)" \
  --include="*.ts" --include="*.js" --include="*.py" .
```

If you find a feature with a UI guard but no matching server guard, that's a P0 (auth bypass via direct API call).

## 12. Console.log / print left in production

```bash
grep -rniE "console\.log\(|console\.debug\(|^\s*print\(" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" .
```

A lot of hits = P2 noise problem + possible PII leakage. Pick the worst offenders for the report.

## 13. Rate limiting on sensitive routes

```bash
grep -rniE "(rateLimit|rate_limit|throttle|express-rate-limit|slowDown)" \
  --include="*.ts" --include="*.js" --include="*.py" .
```

If signup / login / password-reset / payment routes show no rate limit middleware, that's P1.

## 14. CSRF protection

For non-API frameworks (forms posting HTML), look for CSRF token usage:
```bash
grep -rniE "(csrf|csrfToken|XSRF-TOKEN)" --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" .
```

For API-only backends with SameSite cookies, CSRF risk is reduced — note the design and move on.

## 15. RLS / row-level security (for Supabase / Postgres)

```bash
# Find SQL migrations / policy files
find . -path '*/migrations/*' -o -name '*.sql' -o -path '*/supabase/*' | head -20
grep -rniE "(create policy|alter table .* enable row level security|using\s*\(.*auth\.uid)" \
  --include="*.sql" .
```

If user data tables exist without RLS policies referencing `auth.uid()`, that's P0/P1.

## 16. Infrastructure presence

Quick existence checks:

```bash
# Error tracking
grep -rniE "(sentry|datadog|bugsnag|rollbar|honeybadger|newrelic)" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" --include="package.json" --include="requirements.txt" --include="pyproject.toml" .

# Structured logging
grep -rniE "(pino|winston|bunyan|structlog|logger\.info)" \
  --include="*.ts" --include="*.tsx" --include="*.js" --include="*.jsx" --include="*.py" .

# CI
ls -la .github/workflows .gitlab-ci.yml .circleci 2>/dev/null
```

## Output discipline

For every grep hit Dink decides to elevate to the report:
- Open the file and read ~20 lines of context
- Decide whether it's confirmed, suspect, or noise
- If confirmed or suspect, include in the report with `file:line` and a one-line description
- If noise, skip silently (don't pad the report)

Reports should have signal density above 80% — every entry should be actionable.
