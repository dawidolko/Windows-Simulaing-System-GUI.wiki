# Deployment

The live site is https://windows.dawidolko.pl (the canonical URL in `public/index.html`).

## What the repository contains

- No GitHub Actions workflow (`.github/` only has `FUNDING.yml`).
- No `CNAME` file (it was removed in the commit history) and no `homepage` field in `package.json`. The custom domain is therefore configured outside the repository.
- `scripts/not-found.mjs` copies `build/index.html` to `build/404.html` with a "Page not found" title, a `noindex` tag and no boot screen. Its comment says it exists because GitHub Pages serves `404.html` for unknown addresses.

To publish, run `npm run build` and serve the `build/` folder as a static site.

## Environment variables

| Name | Used in | Purpose |
| --- | --- | --- |
| `REACT_APP_EMAILJS_KEY` | `src/components/applications/mail.application.js` | EmailJS public key for the contact form. Inlined into the bundle at build time. |
| `INLINE_RUNTIME_CHUNK` | `build` script | Set to `false` so the CRA runtime is a separate file. |
| `GENERATE_SOURCEMAP` | `build` script | Set to `false` so no source maps are published. |

The Mail app sends with service ID `default_service` and template ID `from_website`; those must exist in the EmailJS account behind the key.

## Service worker

`public/sw.js` fetches pages network-first with a cache fallback and serves content-hashed build assets (`/static/js|css|media/...`) cache-first. Bump the `VERSION` constant to drop old caches on the next activation.
