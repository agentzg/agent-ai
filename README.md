# AGENT website

A single static page - no server, no build step, no dependencies, no cookies.
GitHub hosts it for free.

```
website/
  index.html          the landing page
  .nojekyll           tells GitHub Pages to serve the files as they are
  assets/             app icon (from dashboard/static)
  downloads/          the installer note (the big exe goes to Releases, see below)
  updates/            the update note (manifest + zip go to Releases, see below)
```

## Preview it

```
cd website
python -m http.server 8080
```

Then open http://localhost:8080 .

## Put it on GitHub Pages (no git needed)

1. On github.com: **New repository** → name it e.g. `agent-site`, Public → **Create**.
2. In the empty repo: **uploading an existing file** → drag everything *inside*
   `website/` (index.html, assets/, downloads/, updates/, .nojekyll) → **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)`
   → **Save**.
4. After a minute the site is at `https://<your-username>.github.io/agent-site/`.

## The installer and the updates go in Releases, not Pages

GitHub refuses files over 100 MB, and the installer / update zip are ~280 MB.
Releases take up to 2 GB per file:

1. **Releases → Draft a new release**, tag `v1.0.4`, title `AGENT 1.0.4`.
2. Attach `AGENT-Setup-1.0.4.exe` (and, for later versions, also `manifest.json`
   and `AGENT-x.y.z.zip` from `tools/release.py`).
3. **Publish release**.

Then:

- Installer link: `https://github.com/<user>/<repo>/releases/download/v1.0.4/AGENT-Setup-1.0.4.exe`
- Update address (`"update_url"` in `config/api_keys.json`):
  `https://github.com/<user>/<repo>/releases/latest/download`
  The app asks for `manifest.json` and then the zip by name, and GitHub's
  `latest/download/<file>` always serves them from the newest release - so the
  address never changes when you publish a new version.

Do **not** put API keys, `license.json`, `config/` or `memory/` in here.
