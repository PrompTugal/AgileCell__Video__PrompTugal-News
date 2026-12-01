# Releasing a video

The final video never goes into Git (no file over 2 MB does; `.github/ci/signers.mjs` refuses one). Each approved version is a GitHub Release of this repository, opened as a draft by `.github/workflows/release.yml` and published by Dinis.

1. **Approval.** Dinis approves the exact version (his recording through SG/Send, or his signed approval in the browser once that is the studio standard). The approval is recorded in chronicle.md with the version and the file's sha256.
2. **Manifest.** The lead commits `releases/video-v<N>.json`: `{"title", "notes", "files": [{"name", "url", "sha256", "size"}]}`. Each `url` is a plain https file URL: no vault source, and no URL that carries a key in its fragment or query (so never an SG/Send transfer link), since tags and manifests are public (cl-6.security, 1 Dec). See releases/README.md.
3. **Tag.** The lead pushes an annotated tag `video-v<N>` (matching `^video-v[0-9]+(-pre[0-9]*)?$`), signed by its key. Only the taggers in `.github/ci/signers-pin.json` (the lead) count. The tagged commit must be on dev and pass the signers check.
4. **Draft.** release.yml fetches each file over https, checks size and sha256, and opens a **draft** release with the files attached.
5. **Publish.** Dinis publishes the draft. Nothing is posted anywhere before.
6. **Record.** The lead adds the release link to cell.json and chronicle.md; cl-6.homepage and cl-6.videos point the promptugal.news player at it.

No `video-v*` tag before cl-6.security has post-reviewed release.yml and the signers pin. Working media (clips, voice, drafts, Higgsfield takes) stay in a vault, and finished files go to the media repository (IaC #39) once Dinis decides on it.
