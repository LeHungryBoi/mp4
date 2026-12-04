# Mirrorlock

Mirror an MP4 or MOV by changing only its display matrix. The encoded video and audio payloads are not re-encoded, and the output stays the same size. Processing runs locally in your browser using WebAssembly; files are not uploaded to a server.

## Live site

After GitHub Pages is enabled and the first deployment succeeds:

**https://lehungryboi.github.io/mp4/**

## One-time GitHub Pages setup

1. Open [Repository Settings → Pages](https://github.com/LeHungryBoi/mp4/settings/pages).
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save if GitHub shows a Save button. Do not select `main` or `/docs`; the workflow publishes the built site directly.
4. Open the **Actions** tab and wait for **Deploy GitHub Pages** to finish successfully.
5. Open the live-site URL above.

That is the only repository setting that needs to be changed manually. The workflow builds and deploys on every push to `main`, and can also be started from **Actions → Deploy GitHub Pages → Run workflow**.

## Local development

Requires Node.js 22 or newer.

```sh
npm ci
npm run dev
```

Open http://localhost:8080.

To test the same static output that GitHub Pages receives:

```sh
GITHUB_PAGES=true npm run build:pages
```

The Pages build uses the `/mp4/` base path and the Nitro `github_pages` static preset. It intentionally does not run database migrations: this app is a client-side file tool and does not need a server database.

## Deployment notes

- The Pages workflow publishes `.output/public`.
- `404.html` is generated from the app shell so client-side routes can fall back to the SPA.
- GitHub Pages does not run Node.js server routes, server functions, or a database. The current Mirrorlock tool does its MP4 editing in the browser, so those server features are not required for its core functionality.
