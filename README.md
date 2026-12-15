# Bark CMS on Netlify

**Live:** https://bark-cms-example.netlify.app · **CMS:** https://bark-cms-example.netlify.app/admin · **Demo, no sign-in:** https://bark-cms-example.netlify.app/admin/auth/demo

An example site for [Bark](https://github.com/barkhalla/bark-cms), a small CMS for sites whose content lives in a Git repository. The site is a set of short guides to Bark, and the guides are edited with Bark itself: every page is a Markdown file in this repository, and every save in the CMS is a commit that rebuilds the site.

The same site also runs on Vercel, from [its own repository](https://github.com/barkhalla/bark-cms-vercel) ([live](https://bark-cms-vercel.vercel.app)). The two differ only in how they're deployed.

```
src/content/              what Bark edits
  bark.config.yml         the collections and their fields
  tutorials/*.md          the guides
  pages/home.yml          the home page's title and introduction
  public/media/           pictures; uploads from Bark land here
src/site/site.css         the look: Bark's Classic theme, with view transitions between pages
build.mjs                 reads src/content, writes dist/ (no Bark import)
```

## On your computer

```bash
npm install
npm run dev      # the site at http://localhost:5174, rebuilt on every page load
npm run cms      # Bark at http://localhost:5173, editing src/content directly, no sign-in
```

## Deploying

```bash
npm run build    # node build.mjs && bark build --base /admin --out dist/admin --content src/content
```

`netlify.toml` sets the build and publishes `dist`. `bark build` adds the CMS files in `dist/admin` and a function that answers only `/admin` and `/admin/*`. Set these in Site configuration → Environment variables:

| Variable | Value |
|---|---|
| `GITHUB_REPO` | `barkhalla/bark-cms-netlify` |
| `GITHUB_BRANCH` | `main` |
| `GITHUB_CONTENT_DIR` | `src/content` |
| `GITHUB_CLIENT_ID` | from the GitHub App |
| `GITHUB_CLIENT_SECRET` | from the GitHub App (secret) |
| `SESSION_SECRET` | `openssl rand -base64 32` (secret) |

The GitHub App's callback is `https://bark-cms-example.netlify.app/admin/auth/callback`. Make it installable on **Any account**: GitHub only lets the owner sign in with a private app. `npx github:barkhalla/bark-cms init` creates the app for you. See [Deploying Bark](https://github.com/barkhalla/bark-cms/blob/main/docs/deploying.md).
