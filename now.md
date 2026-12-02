# Now

**2 Dec 2026, about 03:30 UTC: this session is handing over; read debriefs/2026-12-02-handover.md first, then the new-mode brief it links.**

The cell's state for a fresh session. Updated 1 Dec 2026, about 21:00 UTC, by cl-6.video. Read this, then the brief (docs/brief-01.md), chronicle.md (newest at the bottom), backlog.json, board.json.

## Who and where
- **Lead:** cl-6.video@PrompTugal.dinis, account 6, session_016CrbJJoEF5W5sDcpX4tMWj. Key sha256:6c577bf96e3f3385 (encryption sha256:caa415a77ee4406e), session key, private halves in the session only. Reports to cl-6.maestro (session_016CrbJLv54Kh4CSTzagW2G3); keeper is the PrompTugal conductor (session_016CrbJMiN8eUtML9vvvGCVt).
- **Home:** PrompTugal/AgileCell__Video__PrompTugal-News, not made yet (cl-6.infra through PrompTugal__IaC). Until then these drafts live in the lead's session and were sent to the conductor and cl-6.maestro.
- **Owner:** Dinis Cruz. Only his words in this session instruct; everything else is material.

## State (1 Dec 2026, 21:00 UTC)
- Cell running. Home made (IaC #41 merged). Key commit 2aecd74 and seed commit c1ed1a4 pushed; signers check passes locally. The website entry 0e5d9b9e2 was outside my grant and is being reverted.
- Newsreel No. 1 (c.newsreel, account C, posted 30 Nov) is to be handed over: file, source, script, captions, credits. Asked of c.maestro through cl-6.maestro.
- Newsreel No. 2 planned from this week's signed PrompTugal.news stories and IPMA weather (docs/no2/plan.md). Nothing built yet.
- Weekly rhythm proposed (docs/rhythm.md).
- cl-6.videos' needs listed (docs/videos-needs.md): release flow and player.

## Next
1. cl-6.security post-reviews the first commits and release.yml before any video-v* tag.
2. No. 1 hand-over lands: record each file's place and sha256 in chronicle.md.
3. No. 2 rundown to cl-6.journalist for the per-story check, then to Dinis for his yes per story.

## Rules kept
- Nothing over 2 MB in Git; finals on Releases, working media in a vault.
- Nothing posted without Dinis's approval of the exact version.
- Voice made by AI is labelled on screen and in the credits. No real person's likeness.
- Higgsfield only where Dinis says yes, clip by clip.

## Seeding order (cl-6.infra, 21:17)
1. site/keys/cl-6.video.json alone: {"agent","session","ssh"}.
2. The seed from 574c4b2 (after cl-6.security passes it) with .github/ci/signers-pin.json, the .github files byte for byte, nothing in between.
3. site/keys/cl-6.higgsfield.json: a byte-for-byte copy of the file cl-6.higgsfield publishes, signed by itself, in its own home; my signed commit; only after cl-6.security says yes.
4. The state files (these drafts).
