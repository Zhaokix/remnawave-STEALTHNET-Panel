# Security & Privacy Review (tracking / backdoor / abuse risks)

Date: 2026-02-15
Scope reviewed: backend Flask API, Telegram bot integration, MiniApp frontend, webhook handlers, env/docker defaults.

## Executive summary

No explicit spyware/backdoor code was found (e.g., keylogger, hidden remote shell, obfuscated credential exfiltration loops).

However, there are several **high-risk security issues** that can let an attacker:

1. Impersonate users and obtain JWT via `telegram_id` only.
2. Mark payments as paid by calling unsigned webhook endpoints.
3. Leak sensitive information via overly verbose webhook logging.
4. Accidentally deploy with weak/default credentials or leaked sample credentials.

## Findings

### 1) Critical: token issuance by `telegram_id` without Telegram signature validation
- Endpoint `/api/bot/get-token` returns JWT for a user if caller provides existing `telegram_id`.
- No verification of Telegram `initData` signature in this endpoint.
- MiniApp frontend sends only `telegram_id` when requesting token.

**Risk:** account takeover by guessing/knowing Telegram ID.

### 2) Critical: unsigned webhook handlers can mark payments as PAID
Multiple webhook handlers set `payment.status = 'PAID'` without signature/HMAC verification in handler logic:
- FreeKassa
- Robokassa
- URLPay
- Tribute
- Monobank
- BTCPayServer (event-based but no signature check in route)

**Risk:** fake payment confirmation and unauthorized service activation.

### 3) High: webhook payload logging may leak PII/payment metadata
Platega webhook logs full incoming JSON payload.
Some handlers also log full request dictionaries.

**Risk:** sensitive data leakage into logs (which are often shipped/stored broadly).

### 4) Medium: permissive CORS preflight (`*`) on miniapp static routes
MiniApp routes respond with `Access-Control-Allow-Origin: *`.

**Risk:** generally low-to-medium for static resources, but weakens origin boundary assumptions and can amplify misuse when combined with weak auth endpoints.

### 5) Medium: insecure/default credential patterns in deployment examples
- Docker compose includes fallback DB password `stealthnet_password_change_me`.
- `env.example` contains a value-looking SMTP password string in plain text sample.

**Risk:** accidental insecure deployment or secret reuse.

### 6) Privacy/tracking observations
- No Google Analytics / Mixpanel / PostHog / Sentry trackers found in reviewed source files.
- External client-side dependencies observed: Telegram WebApp JS + Google Fonts.
- System intentionally sends operational notifications with user metadata to admin Telegram group (documented behavior, not hidden tracking).

## Recommended remediation (priority order)

1. **Block token impersonation immediately**
   - For `/api/bot/get-token`, require and verify Telegram `initData` hash server-side.
   - Reject requests that provide only `telegram_id` without cryptographic proof.

2. **Enforce webhook authenticity per provider**
   - Add HMAC/signature/IP verification for every payment webhook.
   - Reject unsigned/invalid requests before touching payment state.

3. **Reduce sensitive logging**
   - Remove raw payload logs or mask PII/secrets.
   - Keep minimal event IDs/statuses only.

4. **Harden defaults**
   - Remove weak fallback passwords in compose examples.
   - Replace any real-looking sample secrets with placeholders.

5. **Defense in depth**
   - Add rate limits on token/webhook endpoints.
   - Add anomaly monitoring for repeated webhook retries / mass token requests.

## Notes on tooling
- Static review was performed with code search and manual inspection.
- Dependency vulnerability audit (`pip-audit`) could not be executed in this environment due package index/proxy restrictions.
