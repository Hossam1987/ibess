# BESS Market Intelligence Dashboard — Vercel Verified

This package keeps **npm** and makes the self-contained dashboard deterministic on Vercel.

## Why this version is safer

The uploaded dashboard is a self-contained `index.html` with React, ReactDOM, data and references inlined. This package adds a real Vercel build path:

- `npm install` runs safely with no dependencies.
- `npm run build` copies `index.html` into `dist/index.html`.
- Vercel serves the `dist` output folder.
- No `package-lock.json` is created or required.
- No external `vendor/` folder is required.

## Vercel settings

Use exactly:

```text
Framework Preset: Other
Install Command: npm install --no-package-lock --no-audit --no-fund --legacy-peer-deps
Build Command: npm run build
Output Directory: dist
```

## GitHub repository root must contain

```text
index.html
package.json
vercel.json
build-static.js
.npmrc
.gitignore
README.md
```

## Important cleanup before upload

Delete old files from GitHub before uploading this version:

```text
package-lock.json
node_modules/
dist/
```

## Local verification

```bash
npm install --no-package-lock --no-audit --no-fund --legacy-peer-deps
npm run build
npx serve dist
```

Then open the local URL.
