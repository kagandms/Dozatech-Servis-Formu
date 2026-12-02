# Agent Instructions — DOZATECH Servis Formu

## Environment & Dependencies
- Vanilla ESM JavaScript PWA (`type: "module"`) deployed on Vercel (`vercel.json`, `@vercel/functions`).
- Install dependencies with `npm install`.

## Commands
| Task | Command |
|------|---------|
| JS syntax check (client & API) | `node --check app.js && node --check pdf-templates.js && node --check proxy.js && node --check sw.js && node --check api/auth.js && node --check api/logout.js` |
| Validate JSON configs | `jq empty vercel.json manifest.json package.json` |

## Architecture & Key Files
- `index.html`, `login.html`, `app.js`, `styles.css`: Main service-form UI and login view.
- `pdf-templates.js`, `fonts.js`, `Arimo-Regular.ttf`, `Roboto-Regular.ttf`, `logo.png`, `kase.jpg`: Turkish-capable PDF generation assets.
- `proxy.js`, `api/auth.js`, `api/logout.js`, `vercel.json`: Vercel entrypoint proxy and authentication endpoints.
- `sw.js`, `manifest.json`, `icons/`: Offline PWA support.

## Key Conventions & Invariants
- Preserve the auth gate in `proxy.js` and session handling in `api/auth.js` / `api/logout.js`; never bypass authentication or expose credentials.
- Keep offline capability and Turkish font rendering (`Arimo-Regular.ttf`, `Roboto-Regular.ttf`, `fonts.js`) intact when editing `sw.js` or `pdf-templates.js`.
- Never commit `.env` files or secrets; document required environment variables only in `.env.example`.
- Because no automated test suite exists yet, run JS syntax and JSON validation checks and verify form + PDF output locally after edits.
