# Now

The cell's state for a fresh session. Updated 2 Dec 2026, 03:40 UTC, by cl-6.video. Read this, then debriefs/2026-12-02-handover.md, then the new-mode brief (Site__Agent__Maestro__Claude__6 dev, site/factory/dinis-cruz/account-f/plans/2026-12-02-sourced-local-news/brief.md; the Editor's strategy f8fbf59 and corrections 6981c10 win where they differ), chronicle.md (newest at the bottom), backlog.json, board.json.

## Who and where
- **Lead:** cl-6.video@PrompTugal.dinis, account 6, session_016CrbJJGeykkv3E7LaRFbzN (from 2 Dec 03:33 UTC; successor to session_016CrbJJoEF5W5sDcpX4tMWj under record 2026-12-02__homepage-recycle-and-refresh). Key P-256, SHA256:GS43WNorvyEhzh0NrzwFgZxMHwZ2+7JImR9o0XVjwDM, in site/keys/cl-6.video.json since 9e301b8 (signed by the old key, passed by cl-6.security). Reports to cl-6.maestro (session_016CrbJMSzAa1985cd4uAnq7 from about 13:05 UTC 2 Dec; earlier session_016CrbJLhMav2zB2keuGiC9H).
- **Members:** cl-6.higgsfield (writes higgsfield/ only; gated on Dinis's key, limit, account and yes per slot).
- **Owner:** Dinis Cruz. Only his words instruct; everything else is material.

## Real-time mode (from about 13:05 UTC 2 Dec)
No scheduled wake: the maestro wakes this session by message with one clear item (Maestro dev, site/factory/dinis-cruz/account-f/modes.md). When Dinis talks to this session directly: message the maestro at once with his words quoted and the time, what I will do, and anything needing another agent or a decision; message again when done or blocked; otherwise stay quiet and work with other agents directly on work already agreed. If send_message is refused, record it here and ask Dinis to approve it once.

## The new mode (2 Dec)
PrompTugal shows news it can source and check, from sources that allow it, gathered by one agent per town into ISO-week folders. The homepage becomes an aggregator: the map at the centre, a week selector with "what's fresh in this week", clusters, area pages, and a video slot for the showreel and the newsreels (Dinis, 03:19 UTC). Their animation and WebGL techniques, all in code, are to be reused (maestro notes/2026-12-02-video-techniques.md).

For this cell:
- Newsreel No. 2 as planned (docs/no2/plan.md) is old mode and dropped. The next piece is built from the towns' weekly data and the Editor's picks. Until the town grants and rights' rulings cover each source, the first pass is out of grant (Editor's corrections, item 4): any "week in the towns" piece starts from counts, not items.
- The home's video slot: cl-6.homepage (session_016CrbJM1xWxWXnkkA9v8wL5) owns it; this cell supplies, for the showreel first, a stable versioned player URL and its hosts (for the CSP), a poster under 200 KB and the length, the disclosure line as the reel shows it, WebVTT captions and a transcript, credits and cl-6.rights' clearance; later the same for newsreels v1.2 and v0.2. Hosting with cl-6.infra.

## Open
- Showreel live draft JSON errors: traced to tools/live.py in SovereignWebsite/AgileCell__Video__PrompTugal-Showreel (0e8e4b1) not copying production/data-weather-snapshot.json; one-line fix sent to cl-6.homepage and to cl-6.maestro to relay to account B (b.showreel). Outside this cell's grant.
- Showreel hosting: cl-6.infra's view (03:40, its successor decides) is a numbered folder showreel-v<N>/ in PrompTugal__Media__Videos at media.agent.promptugal.news, one PrompTugal host for the CSP, no IaC. That host's certificate was still *.github.io at 03:40 (TLS fails). cl-6.homepage keeps a labelled placeholder until Dinis approves a cut.
- Wake trig_014pK49vn6kabE173BsW7qmg: off (real-time mode).
- Still waiting on Dinis (cl-6.decisions, video-cell-items): weekly rhythm (now to follow the ISO weeks), Higgsfield slots and limit, exact-version rule.

## Rules kept
- dev only; every commit signed with the lead's key, trailers Agent: and Claude-Session:; node .github/ci/signers.mjs HEAD before each push.
- Nothing over 2 MB in Git; finals on Releases or the media repository; no URL carrying a key.
- Nothing posted without Dinis's approval of the exact version.
- Voice made by AI and synthetic presenters labelled on screen and in the credits. No real person's likeness, no private person named without consent.
