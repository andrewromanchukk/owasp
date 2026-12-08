# owasp — portfolio + CI/CD security lab

A simple static portfolio site, used as a hands-on lab for implementing the
controls from the **OWASP Top 10 CI/CD Security Risks**.

## Site

Plain HTML/CSS/JS, no build step:

- `index.html` — the page
- `styles.css` — styling
- `main.js` — a tiny bit of script

Open `index.html` locally, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## CI/CD security

Remediation progress is tracked in [`SECURITY.md`](./SECURITY.md).

- [x] Deploy workflow gated on a protected `production` environment (CICD-SEC-1)
- [ ] Branch protection ruleset on `main` (CICD-SEC-1)
