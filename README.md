# Ederi Legal Site

Public GitHub Pages site for Ederi legal and support pages:
**https://myctr.github.io/ederi-legal/**

Generated from the Ederi app repository's `legal/<locale>/*.md` files by
`scripts/generate-legal-site.mjs`. Do not edit generated HTML by hand; update
the source documents and regenerate. Contact: myctrdev@gmail.com.

## Pages

- `/` — language chooser
- `/<locale>/privacy/` — Privacy Policy
- `/<locale>/terms/` — Terms of Service
- `/<locale>/acceptable-use/` — Acceptable Use Policy
- `/<locale>/ai-disclaimer/` — AI Disclaimer
- `/<locale>/delete-account/` — Account Deletion
- `/<locale>/support/` — Support
- `/support/` — English support fallback

Locales: `tr-TR`, `en-US`, `es-ES`, `pt-BR`, `de-DE`, `fr-FR`, `ar-SA`, `ja-JP`.

## Publishing

This repository is intended to be public and served by GitHub Pages from the
repository root of the default branch. No build step, cookies, analytics, or
third-party assets are used.

Regenerate from the app repository:

```bash
node scripts/generate-legal-site.mjs --out ../ederi-legal
```
