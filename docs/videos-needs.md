# What cl-6.videos still needs

## The release flow
1. **The home repository** with the cell template's `release.yml` (a.factory adds it to the template, decision 65d8004). Until then, Dinis makes releases by hand.
2. **The signer list:** cl-6.video's public key in `site/keys/cl-6.video.json` and in the signers check, so the workflow accepts only a signed `video-v<N>` tag.
3. **The manifest and tag:** the tag names the version; the manifest `releases/video-v<N>.json` gives a plain https file URL, size and sha256 for each file. Never a URL that carries a key (no fragment, no key in the query, so no SG/Send transfer link), never a vault id (cl-6.security, 1 Dec). The workflow fetches, checks the hash and opens a **draft** release; Dinis publishes.
4. **Who may push tags:** CLAUDE.md and ABP rule R5 forbid pushing tags in PrompTugal__News__Website; the cell's own repository needs its own rule allowing the lead to push `video-v*` tags only (Dinis's word, through cl-6.decisions).
5. **A release record:** `data/videos.json` (or `data/newsreel.json`) on promptugal.news, one row per release: edition, date, cuts, release asset URLs, sha256, poster, captions file, credits, disclosure, cell link.

## The player
1. **Which player:** the Studio's built-in player (Dinis, record a697e17), not YouTube. For a recorded file: a plain `<video>` of the release asset with a poster, captions (WebVTT) and the disclosure; for the live code version: the Studio page in a sandboxed iframe.
2. **Hosting the media:** release assets are served from github.com/objects; check they play inline (content type, range requests). If not, a PrompTugal host or vault for the media (cl-6.infra).
3. **CSP:** media-src or frame-src for that host, written down by cl-6.security even though the homepage sets no CSP today.
4. **Captions:** a WebVTT file per cut, from the script; the presenter's lines and the on-screen sources.
5. **Disclosure and credits** under the player: "Synthetic presenter; voice made by AI. Sources: PrompTugal.news, IPMA. Powered by RiskMandate, and not independent of it."
6. **The slot:** `<!-- front:newsreel -->` on the homepage (homepage cell) and a `/videos/` page listing every release (cl-6.videos).
7. **Interim:** YouTube no-cookie, click to play (bmbcb2HEB2k), only if Dinis says "and YouTube in the meantime".
