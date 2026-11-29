<div align="center">

# Security policy

*Responsible disclosure for Elvian*

</div>

## Reporting a vulnerability

Please **do not** open a public issue for a security problem.

1. Use GitHub's private reporting: **Security → Report a vulnerability** on the repository, **or**
2. Message the developer on [LinkedIn](https://www.linkedin.com/in/tonmoy-kumar-deb-45b4a9449/) or [Instagram](https://www.instagram.com/tonmoy_deb339/) and ask for a private channel.

Please include what you found, the steps to reproduce it and the possible impact. We aim to acknowledge reports within **7 days** and to fix confirmed issues as quickly as is reasonable. We will credit you if you wish.

## In scope

The Elvian web pages, the optional backend (`server.js`), account sync, the prompt limit and its refill timer, and the lock code.

## Out of scope

Findings in third-party services (AI providers, Google, GitHub, hosting providers), social-engineering, and denial-of-service by traffic volume.

## Please

Test only on your own data and accounts, do not access other people's data, and give us reasonable time to fix a problem before sharing it.

## What protects Elvian today

- Escaped output and a Content-Security-Policy in the app.
- Backend: origin allow-list, request validation and size limits, rate limiting, brute-force limits on the lock code, constant-time comparisons.
- Google sign-in tokens are verified with Google and checked against the Client ID; the backend issues its own signed, expiring session tokens.
- Synced chats are encrypted with AES-256-GCM before they are stored, under a pseudonymous key. The lock code is stored only as a salted scrypt hash.
- Secrets live in environment variables (`.env` is never committed).

## Supported versions

Only the latest version on the `main` branch is supported.
