# Authentication

Curodav is single-user by design — there's no user management, no roles, no sharing between accounts. Login is entirely optional and off by default for a plain local run; it's controlled by two environment variables (see [Getting Started](Getting-Started)):

```
CC_AUTH_USERNAME=you
CC_AUTH_PASSWORD=your-password
```

Set both, and every page requires signing in. Leave both unset for local development, and the app stays fully open, exactly as it always has been.

## Production deployments require it

A real deployment (via `curodav-ctl`) defaults to *requiring* an account: if you haven't pre-configured `CC_AUTH_USERNAME`/`CC_AUTH_PASSWORD`, the app forces you through a one-time setup page on first visit instead of running open. That setup page also lets you connect to your CalDAV/CardDAV server right there, if you haven't already.

## What login actually protects

A signed, `HttpOnly` session cookie, valid for 30 days, covers every route in the app — every page and every API endpoint, with no exceptions that could be accidentally missed as new features are added. A handful of things stay deliberately reachable without logging in: the login page itself, static assets, and a Published List's public link (see [Published Lists](Published-Lists)) — so a link you've already shared with someone keeps working.

Failed login attempts are rate-limited per IP address (a short cooldown after several wrong guesses in a row). The app also verifies the origin of any request that changes data while you're signed in, as a defense against a malicious site trying to make requests on your behalf, and sends standard security response headers on every response.

## What it doesn't do

No TLS of its own — Curodav expects to run on a trusted network (like Tailscale) or behind something that terminates TLS for it. No password reset flow (there's one account; change the environment variable or reconfigure it in Settings). No account lockout beyond the simple rate limit above.
