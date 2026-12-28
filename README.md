# Sunnypaws-privacy

Public privacy pages for the **Sunny Paws: Fluffy Valley** app for iOS and Android, by Canal Grid. Static HTML in Thai and English, no build step, nothing loaded from other sites. Served by GitHub Pages.

| Page | File | URL |
|---|---|---|
| Privacy policy | `privacy/index.html` | `https://canalgrid.github.io/Sunnypaws-privacy/privacy/` (English: add `#en`) |
| Privacy policy (root copy) | `index.html` | `https://canalgrid.github.io/Sunnypaws-privacy/` |
| Delete your data | `privacy/delete-account.html` | `https://canalgrid.github.io/Sunnypaws-privacy/privacy/delete-account.html` |

`index.html` is `privacy/index.html` with its links pointing into `privacy/`. After editing `privacy/index.html`:

```sh
sed -e 's|href="delete-account.html|href="privacy/delete-account.html|g; s|\.\./icon.png|icon.png|g' privacy/index.html > index.html
```

## What the app has to do so that this policy is true

- Save the farm, pictures and settings on the device only, and send none of them anywhere.
- No sign-in and no entry code. Save no password, PIN, one-time code or anything worked out from one.
- No advertising, analytics or crash-report SDK. No advertising or device identifiers.
- No access to location, contacts, camera or microphone. The photo library only to add a picture the player saves.
- No real-money purchases yet.

The trial version on the web is not covered: it is hosted differently and has an entry code.

## Update the pages and their date before any of these goes live

- buying diamonds with real money (purchase records, refunds)
- ads or analytics of any kind
- sign-in, cloud save or notifications
