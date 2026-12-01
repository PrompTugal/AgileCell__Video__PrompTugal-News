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

- `url`: a plain https file URL. No vault source, and no key in the URL: no fragment, no key in the query, so never an SG/Send transfer link (it carries the decryption key).
- `name`: a plain file name.
- `sha256` and `size`: of the exact file Dinis approved.
