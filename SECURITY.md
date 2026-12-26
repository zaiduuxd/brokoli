# Security Policy

brokoli is a Go SQL project with API, engine, crypto, security, and store components. Because it may process untrusted queries and stored data, security reports are welcome.

## Supported versions

Security fixes are applied to the latest code on the `main` branch and to the latest published release, where one exists. Please update to the latest version before reporting a problem, unless the problem prevents you from updating.

## Reporting a vulnerability

Please do not open a public issue for a suspected vulnerability. Report it privately instead:

1. Use GitHub private vulnerability reporting for this repository, if it is enabled under the Security tab.
2. If that is not available, contact the maintainer privately through the contact details on their GitHub profile and ask for a private channel before sharing details.

A useful report includes:

- A clear description of the issue and its impact.
- The affected area, for example `api/`, `engine/`, `crypto/`, `security/`, or `store/`.
- Steps to reproduce, including the smallest example query or request that triggers the issue. Please use made up data rather than a real database.
- Your Go version, operating system, and how brokoli was built or run.
- Any suggested fix, if you have one.

## What to expect

The maintainer will acknowledge the report, investigate, and work on a fix. Please allow a reasonable amount of time for a fix to be prepared before disclosing the issue publicly. Reporters who wish to be credited will be named in the fix commit or release notes.

## Scope notes

- Treat SQL input, API requests, and imported data as untrusted. Reports about authentication bypass, injection, data exposure, crashes, or excessive resource use triggered by crafted input are in scope.
- Do not include passwords, tokens, private keys, or production database contents in reports, tests, or fixtures. Redact them and use synthetic examples instead.
