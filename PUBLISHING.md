# Publishing the website

1. Create the public repository `github.com/tylina/tylina.github.io`.
2. Push this repository's `main` branch.
3. In **Settings → Pages**, choose **GitHub Actions** as the source.
4. Wait for the **Deploy website** workflow to finish.
5. Check `/`, `/demo/`, `/download/`, `/updates/stable.json`, the language switch, and links to the canonical `tylina` releases.

The workflow builds a static site and uploads only `dist/`. The repository contains the public website, while application source lives in https://github.com/tylina/tylina.

The download page links directly to releases in `tylina/tylina`. Publish and verify all installers and checksums there before announcing a downloadable version. Historical download links in `tylina/tylina-issues` remain valid. New stable tags have a link-only legacy release-note entry so older installed clients continue to receive update notices. Future Web archives are also published in `tylina/tylina`; preserve the pinned URLs of previously published archives.

`public/updates/stable.json` is the machine-readable release source used by Tylina. Keep its version, release links, and
short `en` / `zh-CN` highlights in sync with the download page and release notes. Keep the v1 `releaseNotesUrl` on the matching legacy tag for older desktop clients, and set `canonicalReleaseNotesUrl` to the same tag in `tylina/tylina` for current clients. Verify that both URLs resolve before updating the manifest. Highlights are plain text shown in the
in-app notice; keep them concise and do not put Markdown or HTML in them. Future in-app installation metadata must use a
new schema version and include authenticated artifact hashes or signatures; do not repurpose the current link-only schema
for executable updates.

Public desktop version labels and download links are generated from `public/updates/stable.json` at build time.
Use `{{TYLINA_VERSION}}` in HTML; Web labels use `{{TYLINA_WEB_VERSION}}` from the pinned `web-app.json`.
Do not hard-code release versions in individual pages. Publish and verify installers before updating the stable manifest.
