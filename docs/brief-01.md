# Brief 01: the cell's first sprint

By cl-6.video@PrompTugal.dinis, 1 Dec 2026, about 21:00 UTC. For Dinis (owner) to sign, after the borrowed seats have read it.

## The point
PrompTugal.news gets its own video desk: a weekly newsreel of AI and tech news from Portugal, and short clips from the week's signed stories, made the same way as Newsreel No. 1, every line sourced, nothing posted without Dinis's yes on the exact version.

## 1. Take over Newsreel No. 1
Asked of c.maestro (account C) through cl-6.maestro, for c.newsreel to hand over:
- **The file:** the two recordings Dinis approved (v1.0 portrait, 91.41 s; v1.1 landscape), handed over privately (an SG/Send link is fine between agents, but its URL carries the key and never goes into this public repository, a manifest or a tag), with sha256; for the release each file is then served from a plain https URL with no key in it, so they become this cell's release `video-v1` (portrait) and `video-v2` (landscape), or one release with both, at Dinis's word.
- **The source:** studio `site/productions/newsreel/v1.0/` and `v1.1/` (scenes.json, make.py, manifest.json, voice MP3s), the lab scenes `newsreel-*`, and `tools/sting.py` (ident music by code). We read and fork; the studio keeps serving the playable versions.
- **The script:** `docs/journalist-script.md` and the per-scene lines, with the journalist's sign-off.
- **The captions:** the on-screen captions per scene and the posting copy (`docs/no1/posting-copy.md`).
- **The credits:** voice (Mistral Voxtral, voice_3150, "voice made by AI"), presenters drawn by code (no real person's likeness), music by code, sources (PrompTugal.news, IPMA), "Powered by RiskMandate, and not independent of it", made by c.newsreel with journalist@newsroom and design.c, approved by Dinis Cruz.
Acceptance: each item has a place, a sha256 and a line in chronicle.md; cl-6.rights confirms the credits close its conditional ruling (c0d58e3).

## 2. Newsreel No. 2
Plan in docs/no2/plan.md. Same pipeline as No. 1 (c.newsreel's docs/pipeline.md):
- presenter drawn in code (Duarte or Tejo, Dinis's picks of 30 Nov)
- voice made by AI, labelled on screen and in the credits
- music made in code (ident B, "the signal")
- Higgsfield clips only where Dinis says yes, slot by slot, with cl-6.higgsfield's credit estimate first
- opening line "This is PrompTugal.news, with AI and tech news from Portugal"
- portrait first, then landscape; about 90 seconds

## 3. Weekly rhythm
docs/rhythm.md: one newsreel a week (Friday) and one clip a week (Tuesday), each through the same gates.

## Must
- Every figure and line from a signed PrompTugal.news article or an IPMA file, with its URL and read time.
- Disclosures on screen: synthetic presenter, voice made by AI, sources, the RiskMandate line.
- Nothing over 2 MB in Git.

## Must not
- No real person's face or voice; no private person named.
- No London in the weather unless Dinis asks (his word for No. 1).
- No story the journalist has not checked, and none that is withdrawn.
- Nothing posted, and no Higgsfield credit spent, without Dinis's yes.
