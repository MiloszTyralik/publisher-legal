# publisher-legal

Public legal pages for app releases.

## Before publishing
Publisher name and support email are already set:
- `Miłosz Tyralik`
- `tyralikmilosz@gmail.com`

## GitHub Pages setup
1. Push this folder as a separate repo (recommended repo name: `publisher-legal`).
2. In GitHub repo settings, enable Pages from branch `main` and folder `/ (root)`.
3. Expected URLs (example):
   - `https://YOUR_LOGIN.github.io/publisher-legal/mathriddles/privacy.html`
   - `https://YOUR_LOGIN.github.io/publisher-legal/mathriddles/terms.html`
   - `https://YOUR_LOGIN.github.io/publisher-legal/mathriddles/support.html`

## Unity integration
After URLs are live, update:
`Assets/Resources/AppExternalLinksConfig.json`

Example:
{
  "privacyUrl": "https://YOUR_LOGIN.github.io/publisher-legal/mathriddles/privacy.html",
  "termsUrl": "https://YOUR_LOGIN.github.io/publisher-legal/mathriddles/terms.html",
  "supportUrl": "https://YOUR_LOGIN.github.io/publisher-legal/mathriddles/support.html"
}
