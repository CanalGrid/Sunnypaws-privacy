# Sunnypaws-privacy

Public pages for the web game **Sunny Paws: Fluffy Valley** by Canal Grid. Static HTML in Thai and English, no build step, nothing loaded from other sites. Served by GitHub Pages.

| Page | File | URL |
|---|---|---|
| Privacy policy | `privacy/index.html` | `https://canalgrid.github.io/Sunnypaws-privacy/privacy/` (English: add `#en`) |
| Privacy policy (root copy) | `index.html` | `https://canalgrid.github.io/Sunnypaws-privacy/` |
| Delete your data | `privacy/delete-account.html` | `https://canalgrid.github.io/Sunnypaws-privacy/privacy/delete-account.html` |

`index.html` is `privacy/index.html` with its links pointing into `privacy/`. After editing `privacy/index.html`:

```sh
sed -e 's|href="delete-account.html|href="privacy/delete-account.html|g; s|\.\./icon.png|icon.png|g' privacy/index.html > index.html
```

## What the policy describes (December 2026)

- The save, pictures and settings stay in the player's browser. No account, no database, no analytics, no ads.
- Hosting by Cloudflare. The entrance check uses country, network name and browser type and stores nothing.
- Two necessary cookies, one of them on iPhone and iPad only.
- No real-money purchases yet.

## Update the pages and their date before any of these goes live

- buying diamonds with real money (payment company, purchase records, refunds)
- sign-in or cloud save, notifications, ads or analytics
- a store app for Android or iOS (add its package name)
- opening the game in more countries
