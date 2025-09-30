# Netlify + Node Function (Option A)

This is a minimal site with a static `index.html` and one Netlify Function at
`/.netlify/functions/hello`.

## Deploy (Import from Git)
1. Push this folder to a GitHub repo.
2. On Netlify: **Add new site → Import from Git**, pick your repo.
3. Build command: `npm install` (or leave blank). Publish directory: `.`
4. Visit your site and open `/.netlify/functions/hello` (or the homepage).

## Local test (optional, with Netlify CLI)
If you have the Netlify CLI installed:
```
npm i -g netlify-cli
netlify dev
```
Then open http://localhost:8888
