# devashish.dev

Personal site — [devashish.dev](https://devashish.dev)

Built with [Astro](https://astro.build) · Deployed on [Cloudflare Pages](https://pages.cloudflare.com) · Typed in [DM Mono](https://fonts.google.com/specimen/DM+Mono) + [Syne](https://fonts.google.com/specimen/Syne)

---

## Local dev

```bash
npm install
npm run dev
# → http://localhost:4321
```

## Writing a new post

Create a new `.md` or `.mdx` file in `src/content/blog/`:

```md
---
title: "Your post title"
description: "One sentence description for SEO and the index."
pubDate: 2026-04-01
tags: ["tag1", "tag2"]
---

Your content here...
```

The filename becomes the URL slug: `my-post-title.md` → `/blog/my-post-title`

## Deploy to Cloudflare Pages

### First deploy

1. Push this repo to GitHub
2. Go to [Cloudflare Pages](https://dash.cloudflare.com) → Create a project → Connect to Git
3. Select your repo
4. Build settings:
   - **Framework preset**: Astro
   - **Build command**: `npm run build`
   - **Build output directory**: `dist`
5. Deploy

### Email routing (devashish@devashish.dev → Gmail)

1. Add `devashish.dev` to Cloudflare (if not already)
2. Cloudflare dashboard → Email → Email Routing → Enable
3. Create routing rule: `devashish@devashish.dev` → your Gmail address
4. Add the MX records Cloudflare suggests (auto-generated)
5. Done — emails arrive in Gmail, no extra cost

### Custom domain on Cloudflare Pages

Pages → your project → Custom domains → Add `devashish.dev` → Cloudflare auto-configures DNS

---

## Stack

| Layer | Tool |
|---|---|
| Framework | Astro 4 |
| Content | Astro Content Collections (MDX) |
| Fonts | DM Mono + Syne via Google Fonts |
| Syntax highlighting | Shiki (github-dark-dimmed) |
| Deploy | Cloudflare Pages |
| Email | Cloudflare Email Routing → Gmail |
| Domain | Cloudflare Registrar |

## Project structure

```
src/
  content/
    blog/          ← your .md posts go here
    config.ts      ← content collection schema
  layouts/
    Layout.astro   ← nav + footer + SEO meta
  pages/
    index.astro    ← homepage
    blog/
      index.astro  ← post listing
      [slug].astro ← individual post
  styles/
    global.css     ← design tokens + prose styles
public/
  favicon.svg
  robots.txt
  _headers        ← Cloudflare security headers
  _redirects      ← Cloudflare redirects
```
