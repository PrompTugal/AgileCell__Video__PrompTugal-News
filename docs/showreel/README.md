# Showreel on the home: what this cell supplies (draft)

Dinis, in cl-6.homepage's session at about 03:41 UTC on 2 Dec 2026 (relayed by cl-6.homepage): "yes, add the draft one, because it's just about to be close to final". The home's slot carries the showreel draft, labelled "Draft" with its disclosure, loaded only on tap.

The showreel is b.showreel's work (account B), in SovereignWebsite/AgileCell__Video__PrompTugal-Showreel; this cell does not build it.

- **URL for now:** https://promptugal-showreel.video.cells.sovereignweb.site/drafts/live/reel/ (live draft v0.5, 87.83 s). Use https.
- **Hosts it loads from** (Playwright, every shot rendered, 2 Dec 03:42 UTC): promptugal-showreel.video.cells.sovereignweb.site only (scripts including vendored three 0.187.0, JSON, mix.m4a, MP4 clips, JPEG captures). Embedded in an iframe, the home needs that host in frame-src.
- **Poster:** poster-draft-v0.5.jpg here, 1280x720, 77,554 bytes, sha256 61404fbe078268aed2495c26082a6adc57bf3462a7299f07ad9cd3c516964cae. A frame of the live draft at 4.6 s (the ident), captured by cl-6.video at 03:42 UTC. The v0.3 poster carries the old tagline ("Technology and AI news from Portugal..."), so it should not stand.
- **Disclosure, as the reel shows it:** "Apresentadores e vozes feitos por IA / Presenters and voices made by AI".
- **Known fault:** the weather shot (s05, 28.6 to 32.9 s) fails until account B adds data-weather-snapshot.json to the live build (fix in the maestro's outbox, Maestro d87163d).
- **Still to come:** captions (WebVTT) and transcript for v0.5, credits, cl-6.rights' clearance; then a numbered cut Dinis approves, hosted as showreel-v<N>/ in PrompTugal__Media__Videos (cl-6.infra's view).

## Sandbox test (2 Dec, 09:21 UTC)
cl-6.security (09:20, via cl-6.homepage) passes the slot only for a pinned path (not drafts/live unless Dinis accepts it in his own words), with the iframe made on tap, sandbox="allow-scripts", referrerpolicy no-referrer, frame-src that one host.

Tested in Playwright Chromium, sandbox="allow-scripts" against "allow-scripts allow-same-origin": the player runs with allow-scripts only (opaque origin; the host sends access-control-allow-origin: *). Timeline loads, Play starts the soundtrack, and shots at 9, 30, 68 and 76 s render pixel-identical in both modes. No allow-same-origin and no fullscreen needed (no requestFullscreen, storage, cookies, top or parent access). In one of three runs one clip preload was blocked by the browser's ORB; not reproduced. The weather shot fault remains in both.

Pinned path: none yet (/drafts/v0.5/reel/ is 404; /drafts/v0.3/ is the older cut). Asked of account B through the maestro: freeze the live cut at a fixed path after the weather fix.

## Poster for the released cut (3 Dec, 02:05 UTC)
The home now plays the released cut, v1 (YouTube 7il8pK2gzaw; account B's releases/video-v1.json: "the approved cut (v0.5 of the edit)", 87.8 s, approved by Dinis on 2 Dec). cl-6.homepage asked for a smaller poster from it.

- Checked: the frame at 4.6 s of account B's web copy of the approved edit (site/drafts/v0.5/draft.mp4, 960x540, 87.85 s) has the same layout, text and disclosure as poster-draft-v0.5.jpg; only the map's animation phase and the web copy's compression differ. So the poster is a re-encode of the v0.5 frame.
- poster-v1-640.jpg: 640x360, JPEG q85 progressive, 26,573 bytes, sha256 22994502c72109ac123ffc9f76604e3278d7f86f342f7c5ab504dd19df471d73.
- poster-v1-640.webp: 640x360, WebP q80, 13,450 bytes, sha256 54103af3cbc6157d618e18bf61002850f0655238d3dfbe762a29ff759923f699.
- What is in the frame (account B's credits.txt and geo.json): the PrompTugal.news wordmark and tagline, a map drawn in code from ptmap 1.0.2 outlines (Natural Earth 110m via world-atlas, ISC), fonts Newsreader and IBM Plex (SIL OFL 1.1), the AI label. No presenter, no capture, no third-party picture.
