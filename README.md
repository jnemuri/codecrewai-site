# codecrewai-site

Source for [codecrewai.app](https://codecrewai.app) — Fulvue Solutions staging/sandbox site.

## Structure

```
public/         # everything in this folder is what Cloudflare Pages serves
  index.html    # main landing page
  _headers      # security headers (HSTS, CSP, X-Frame-Options, etc)
  *.png         # site images
```

`.git/` lives at the repo root, *outside* `public/`, so it is never deployed or exposed.

## Deploy

Cloudflare Pages — connected to this repo, **build output directory: `public`**, no build command.
