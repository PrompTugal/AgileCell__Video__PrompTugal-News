# Release manifests

One file per release, `video-v<N>.json`, read by `.github/ci/release-fetch.mjs` when the tag is pushed:

```json
{
  "title": "Newsreel No. 2, 4 Dec 2026 (portrait)",
  "notes": "What changed, the sources, and the disclosure.",
  "files": [
    {"name": "newsreel-02-portrait.mp4", "url": "https://...", "sha256": "<64 hex>", "size": 12345678}
  ]
}
```

- `url`: https only. No vault source, no key in a URL.
- `name`: a plain file name.
- `sha256` and `size`: of the exact file Dinis approved.
