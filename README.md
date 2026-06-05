# Spotify x FonCity

Static sponsor deck for Spotify x FonCity at Sun City Takeover 2026.

## Deploy

This folder is ready for GitHub Pages, Vercel, or Netlify.

- `index.html` must stay at the root.
- No build command is needed.
- No framework preset is needed.

### GitHub Pages

Upload the *contents* of this folder to the repo root:

```text
your-repo/
  index.html
  README.md
  vercel.json
  _redirects
  .nojekyll
```

Do not upload `spotify-foncity-github.zip` to GitHub as the website file. GitHub Pages will not unzip it automatically.

In the repo, go to Settings -> Pages:

- Source: Deploy from a branch
- Branch: `main`
- Folder: `/ (root)`

### Vercel

Import the GitHub repo and use:

- Framework Preset: Other
- Build Command: leave empty
- Output Directory: leave empty or use `.`

### Netlify

Drag this folder into Netlify Drop, or upload the zip there.
