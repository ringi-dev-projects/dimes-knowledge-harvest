the `/interview` screen:
1. ✅ the transcript for the AI looks super good! but the user's transcript is gone now. why is it? can we fix it? — Default view now shows live capture (draft) by default, transcript module moved higher, and drafts/finals displayed together with clear badges.
2. ✅ the 'Session length' block can be smaller / more compact. takes too much of space. — Timer selector restyled into compact pills with guidance text.
3. ✅ the 'Coverage progress' auto refresh back to 0 when user start a new interview. but why not to show the total coverage instead of the per interview? — Live updates no longer overwrite historical values (we clamp to previous totals) so aggregate coverage stays visible between sessions.
4. ✅ i don't understand the purpose of the 'Next up' and 'Completed this session' blocks. — Added inline descriptions to explain each list’s role.
5. ✅ the 'Live transcript' is too low, we need to move this block up. — Transcript panel moved directly beneath session controls.

the `/docs/8` page:
6. ✅ in the 'Interview saved', when user click 'View Documentation' button, it redirects user to `/docs/8` page that only have 'No knowledge captured for this topic yet.' for all topics. but it should show some data since the interview finished and the coverage was more than 80%. — Document API now pulls knowledge atoms via the session/company join so captured content appears per topic.
7. ✅ also, in this docs page, all texts should be more visible, don't use gray colors. — Documentation screen refreshed with higher-contrast palette.

the `/dashboard` page:
7. ✅ the 'Interview History & Highlights' block always shows one interview as 'In progress'. the GET `/api/interview/end` API catch the `413` error. the interview was more than 8 minutes. — Increased upload limit on `/api/interview/end` (64 MB) and added friendly error messaging.
8. ✅ the 'Interview History & Highlights' block shows the 'Expert contributor' instead of a captured name. — Added expert name input on `/interview` and pass it through to the session API / dashboard.

---

## Remediation Plan

### `/interview` screen
- ✅ **User transcript missing** — Default transcript view shows live drafts, transcript container moved up, and draft vs. final states surfaced together with badges.
- ✅ **Session length block density** — Timer selector compressed into pill buttons and guidance copy.
- ✅ **Coverage progress reset / totals** — Tool updates now respect previous totals so aggregate coverage never drops to zero when a new session starts.
- ✅ **Queue panels clarity** — Added descriptive helper text under each panel header.
- ✅ **Live transcript layout** — Transcript/review panel sits directly under the controls for quick access.

### `/docs/[id]` page
- ✅ **Empty knowledge sections** — Knowledge atoms now joined through interview sessions so company docs render captured content.
- ✅ **Low-contrast typography** — Updated palette to darker slate colors for better legibility.

### `/dashboard` page
- ✅ **Interview stuck “In progress”** — Raised upload limit on the end-session route and surface a friendly warning when recordings exceed it.
- ✅ **Expert contributor label** — Speaker name field on `/interview` feeds the realtime session so dashboard cards show the captured name (with fallback to default label).
