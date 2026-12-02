# Decision log

Decisions made autonomously during the build, with reasoning. (You asked for
the ambitious-but-real version and said to make judgment calls — here they are.)

## 1. Deployment: GitHub Actions cron, state committed to the repo
Considered: Supabase + edge functions, Vercel cron, a VPS, Claude Code
scheduled sessions. Chose **Actions** because it's free on this repo, has
unrestricted egress (the ATS APIs need it), requires zero new accounts or
credentials, and the repo itself becomes the database (auditable, versioned,
portable). `*/30` cron is the practical floor of GitHub's scheduler — combined
with direct ATS polling this gives minutes-to-~1h detection latency, well
inside the 24h window that matters.

## 2. Discovery: aggregators for breadth, ATS-token harvesting for growth
"Search the entire internet" decomposed into two real mechanisms:
- **Breadth**: the community aggregators (SimplifyJobs, jobright-ai,
  speedyapply, vanshb03) already crawl thousands of career pages hourly.
  Re-crawling those pages myself would be slower and strictly worse — build on
  top, don't reinvent.
- **Growth**: every job URL from any source is mined for ATS board tokens
  (Greenhouse/Lever/Ashby/Workday/SmartRecruiters/Recruitee). Each new token is
  probed and permanently joins the polling registry. So the aggregators keep
  *introducing* companies, and from then on we watch those companies directly —
  faster than the aggregator that introduced them, and covering ALL their
  roles, not just the one posting. First run harvested 200 companies on top of
  the 85 curated seeds; this compounds every run.
- HN "Who is hiring" covers startups that never touch job boards.

## 3. Speed: direct ATS polling is the fast path
Aggregators lag hours-to-days. The ATS boards' public JSON APIs update the
moment a recruiter publishes. Polling ~hundreds of boards every 30 min is
cheap (one GET each) and legal (documented public APIs). Alerts flow to GitHub
issue → mobile push, plus RSS for feed readers.

## 4. Ranking: gates → auditable rubric → learned taste → optional LLM
- Hard gates: senior/staff/intern/PhD-postdoc/clearance/3+ yrs/non-US.
- Rubric (all weights in profile.yaml): role bucket (AI/ML 26 > DS 22 > SWE 20
  > DataEng 18) + sector (healthtech 16 > ai_lab 11 > big_tech 10 > edtech 8 >
  fintech 5) + freshness + explicit new-grad language. Every point is recorded
  in `score_reasons` so a ranking is never a black box.
- Because your stated preferences are vague, the system **learns**: your real
  Notion application history (Amazon, NVIDIA, Microsoft, Google, OpenAI,
  Commure, IXL, Capital One, …) seeds company boosts, and every checkbox you
  tick / `skip` you comment updates the weights. Your taste sharpens the model
  over time without you configuring anything.
- Claude re-rank is optional (needs an API key secret) and only touches
  borderline jobs; the system is fully functional without it. Rationale: keep
  the required-credential surface at zero.

## 5. Notion: write-only integration on your existing tracker
Your Applications DB schema was read live and the payload matches it exactly
(including the `Machine Learning Enginner` option spelling in Position).
Logging is trigger-based (checkbox on the alert issue) rather than scraping
confirmation emails — deterministic, zero false positives, one tap on mobile.
**Missing credential**: a Notion internal-integration token can only be created
by you (2-minute setup in README). Until then, applied entries queue in
`state/applied.json` and backfill automatically once the secret exists —
nothing is lost.

## 6. Resume reframing: kept human, augmented
Full auto-rewriting per role was deliberately **not** built: hallucinated
experience is disqualifying, ATS parsers mangle over-optimized resumes, and
reviewers pattern-match generic LLM output. Instead, with an API key present,
each alert carries a one-line *angle* ("emphasize your clinical-data pipeline
project") — the high-leverage 20% of tailoring while keeping you as the author.
The alert also shows the posting's sector/keywords so gaps are visible at a
glance.

## 7. What was evaluated and NOT built on
- **jobright.ai / Simplify products**: good discovery UIs but closed APIs; we
  consume their public GitHub artifacts instead.
- **hiring.cafe**: excellent aggregator, no official API; scraping their
  private API is fragile + ToS-gray. Skipped; the ATS-direct layer covers the
  same ground.
- **Auto-apply tools (SpeedyApply, Simplify extension)**: complementary to this
  system (use one to fill forms faster if you like); building auto-*submission*
  was out of scope by your framing (you apply manually).
- **LinkedIn/Indeed scraping**: aggressively bot-blocked, ToS-hostile,
  ban-risk on your accounts. Not worth it.

## 8. Big tech custom ATSs
Google/Amazon/Meta/Apple/Microsoft/Netflix run bespoke career sites without
public APIs. They're covered via the aggregators (which specialize in exactly
these companies) rather than direct polling. Workday-based big cos (NVIDIA,
Salesforce, Adobe, …) ARE polled directly.

## 9. Known limitations (deliberate trade-offs)
- Greenhouse fetches skip full descriptions (content=false) to keep runs fast;
  gates that need description text (years-required, clearance) still work for
  Lever/HN and via aggregator categorization. Consequence: some direct-ATS
  postings show as "seniority unclear" and land on the dashboard instead of
  alerts. Erring toward fewer false alerts was the intent.
- Workday tenants are searched with 3 new-grad-ish queries × 3 pages rather
  than exhaustively (some tenants host 10k+ postings).
- GitHub cron jitter means worst-case ~1h detection. Acceptable vs 24h target.
- First CI run bootstraps the whole state; its alert issue is capped at the
  top 25 to avoid a notification bomb.

## 10. Local AI: Ollama companion, on-demand model memory

The cloud crawl must remain useful when Victor's laptop is asleep, so it
continues to use deterministic ranking and queues enrichment naturally in the
committed state. The Mac companion pulls that state and performs optional LLM
enrichment every two hours while awake. Its default is `qwen3:30b`, a 19GB
mixture-of-experts model that fits comfortably on Victor's M1 Max with 64GB
unified memory. Calls use Ollama's native `keep_alive: 0` option and the
companion additionally issues `ollama stop` on exit, so model weights do not
remain resident between tasks. The lightweight local Ollama service may remain
available for the next on-demand request.

## 11. Superseded: checkbox = shortlist, not applied; email confirmation is ground truth
Originally the alert-issue checkbox directly logged "Applied" to Notion.
That's wrong on reflection: ticking a box only records intent, and the user
correctly pointed out they'd checked boxes to save jobs for later, not
because they'd submitted anything. Fixed by splitting the concepts:
- Checkbox → `state/shortlist.json` ("I'm interested"), small ranking boost,
  **no Notion write**.
- A confirmation email landing in the inbox → `email_watch.py` matches the
  sender/subject against the shortlist (or, failing that, anything the radar
  has ever seen) and *that* promotes the entry to `state/applied.json` +
  Notion. This is strictly more truthful: the company itself is the one
  asserting an application exists.
- `applied <url>` comment command still exists as an explicit, immediate
  override for cases email detection can't catch (jobs found outside the
  radar entirely, unusual confirmation wording).
- One-time migration (`migrate-checkbox-applied`): the 11 entries logged
  under the old (wrong) semantics were moved back to the shortlist and their
  Notion pages archived (soft-deleted, recoverable from Notion's trash) via
  the GitHub Actions bot's own `NOTION_TOKEN` — not via the interactive
  Claude↔Notion connector, which is a separate, session-scoped credential
  that isn't available to unattended CI runs.

## 12. Email monitoring needs its own credential, same pattern as Notion
The Gmail/Notion connectors available inside an interactive Claude Code
session are OAuth grants tied to *that session* — they don't exist for the
unattended GitHub Actions runner, which needs its own way in. Two realistic
options: Gmail API OAuth (requires the user to run a one-time consent flow
and mint a refresh token — multi-step, needs a Google Cloud project) vs. IMAP
with an App Password (2 minutes: enable 2-Step Verification, generate a
16-character app password, done). Chose IMAP for setup simplicity, gated on
confirming NJIT actually runs Google Workspace/Gmail (it does, per
ist.njit.edu) rather than Microsoft 365 — if it were Microsoft, IMAP basic
auth wouldn't work at all (Microsoft deprecated it in 2022) and OAuth would
be the only option. Real residual risk: some Workspace-for-Education admins
disable app passwords entirely as a policy matter; `email-verify` surfaces
that immediately with a specific error rather than a silent hang, and the
README documents a forwarding-to-personal-Gmail fallback.

Company matching from an email is inherently fuzzy (sender display name,
domain, or subject-line parsing, scored by normalized token overlap against
known company names) — deliberately biased toward the shortlist first (the
user already flagged interest in that exact posting) before falling back to
anything else the radar has ever seen, and returns no-match rather than a
low-confidence guess when nothing clears a 50% token-overlap bar.

## 13. Checkbox = track in Notion now; Victor flips the status when he applies

Victor's actual workflow (2026-07-10, refining the reversal Codex made the
same day): checking an alert box must create the Notion entry *immediately*,
but with a not-yet-applied status — he then advances the status inside Notion
when he actually applies. So every tracked entry in `state/applied.json`
carries a `stage`: `saved` (checkbox) or `applied` (`applied <url>` comment,
or email detection once its credentials exist — currently shelved). An
applied signal for an already-saved job promotes the entry and patches its
existing Notion page's status rather than creating a duplicate. Notion status
options can't be created via API, so the saved status (`stage_saved`, default
"Not started") is validated against the live schema and omitted — letting the
database default apply — if it doesn't exist. The one-time
`promote-shortlist-applications` workflow moves the 47 existing checkbox
selections into Notion as saved entries.

## 14. Alerts explain the employer, not just the role

Sector scoring remains intentionally coarse because it expresses candidate
preference, but alert display is more specific. A small, auditable context map
labels known employers (such as defense & aerospace, health insurance, medical
devices, semiconductors, or financial services) and says what they do. Culture
Compass industry data fills further gaps; unknown companies are called
"general technology," never the unhelpful "other." This presentation metadata
does not affect ranking.

## 15. Local LLM: the Mac is an enrichment worker, not a server
A laptop can't serve GitHub Actions (asleep, NAT'd), and Actions can't wait on
it. So the architecture is two-tier: Actions stays the always-on heuristic
layer; a launchd agent on the M1 Max runs `radar enrich` every 2h whenever the
machine is on — pull repo, run Ollama locally, push enriched state back. The
cloud never blocks on the Mac; the Mac upgrades whatever it finds when awake.
Provider abstraction (radar/llm.py) means the same code accepts an Anthropic
key, Ollama, or a free Gemini key via any OpenAI-compatible endpoint. Model
default `qwen3:14b` (fast, JSON-disciplined on M1 Max); `qwen3:32b` documented
as the quality upgrade 64GB handles.

## 16. LinkedIn: search the public web about LinkedIn, never scrape LinkedIn
Logged-in scraping risks the user's own account (bans are common and sticky)
and breaches ToS. Instead, Google Programmable Search (free tier) surfaces
public `linkedin.com/posts` hiring posts into the Monday memo as *leads*, not
scored jobs. 80% of the value, none of the account risk.

## 17. Culture data honesty
Culture claims are the easiest place to hallucinate confidently. Rules: the
~40 core dossiers are human-curated (source: `seed`); anything LLM-generated
is permanently labeled `est.` and never silently mixed with curated rows; the
fit score is a deterministic, printed rubric (prestige 25 / wlb 25 / pace 20 /
shutdowns 10 / comp 20, burnout penalty −15 when wlb ≤ 2) rather than LLM
vibes, so a ranking can always be audited. The burnout penalty exists because
"avoid toxic/high-burnout" is a stated *guardrail*, not a preference — Meta
prestige must not be able to buy back a 2/5 WLB.

## 18. Big-co bespoke endpoints: expect drift, design for it
Amazon/Netflix(Eightfold)/Merck(Phenom) verified live on first CI run;
Apple/Google/Microsoft/Tesla/J&J failed initially (WAF/UA/CSRF quirks) —
fixes: browser UA for bespoke endpoints, Apple CSRF handshake, alternate
Phenom hosts. Invalid entries now auto-retry up to 3 probes so fixes take
effect without manual state surgery. Whatever still fails stays a visible
`invalid` in the registry, not a silent gap — and aggregators still cover
those companies. First run with the new harvest patterns grew the registry
457 → 704 companies (Goldman, Amex, Ford, TI, JPMC, plus a wave of hospital
systems via Oracle/iCIMS).

## 19. The Shams rule: blockbusters always get announced (2026-07-11)

Victor was (rightly) furious that 71 Anthropic jobs sat on the dashboard
unalerted: the precision-first gate required explicit new-grad wording, which
direct-ATS postings at elite companies rarely carry. His framing: like Shams
with NBA trades, a blockbuster is news regardless — role-players only when
they fit. So `marquee_companies` in profile.yaml (MANGA + big AI labs +
cracked pharma/medtech, user-editable) bypass the new-grad-evidence
requirement, as does any posting whose salary clears `thresholds.pay_bank`
($150k). Hard gates (senior/intern/PhD/clearance/3+yrs/non-US) and the score
threshold still apply to everyone. The one-time `marquee-backfill` workflow
alerts the strongest recent marquee jobs that the old gate held back.

## 20. Local thinking models must be forced into JSON mode

qwen3:30b (the current Ollama build is a thinking-capable MoE) spends the
entire token budget on reasoning prose — `think: false` is accepted but
ignored, and `/no_think` no longer works — so every dossier parse failed
silently ("generated 0 culture dossiers" while 330 companies lacked one).
Fix: `llm.complete(..., json_mode=True)` sets Ollama's `format: "json"`,
which constrains decoding to valid JSON regardless of the model's thinking
habits. Verified live on the M1 Max. Callers that parse JSON (culture
dossiers, rerank) use it; prose callers (strategist memo) don't.

## 21. One board, a daily best-of, a reconcile sweep, and an LLM scout (2026-07-11)

Four asks from Victor, one design thread — GitHub issues stay the only UI, so
no new credentials:
- **Master board**: weekly alert issues hit GitHub's ~64KB body cap and made
  him bounce between issues. One stable `radar-master` issue now holds every
  open alert-worthy role (≤30 days, best first), body + bot comments as
  pages, rewritten in place each crawl. Checkboxes use the same
  `<!--radar:ID-->` markers; already-tracked jobs render pre-checked;
  applied-sync now also listens to issue_comment *edited* events for ticks on
  the comment pages.
- **Daily best**: a `🏆 Best of <date>` issue (top 10 of the last 24h) posted
  each evening; GitHub's assignment notification is the daily email — zero
  mail credentials. Yesterday's daily issue is auto-closed.
- **Reconcile sweep**: event-driven checkbox sync can drop ticks (deploys,
  outages, the two semantics migrations). A twice-daily idempotent sweep
  parses every radar issue (bodies and comments) and tracks anything checked
  that isn't in applied.json/Notion. Nothing Victor checks is ever lost.
- **LLM scout**: aggregators miss random-but-great healthcare/wearables
  employers (WHOOP was the trigger; it and ~16 peers are now also seeded).
  Weekly, the Mac's local model proposes companies + ATS-token guesses,
  which enter the registry as `origin: scout` candidates for the normal live
  probe — wrong guesses die in the probe, so hallucination risk is contained.

## 22. The platform: a static single-file app, the repo stays the backend (2026-07-11)

Victor asked for "the dream system" — a website with every job ever seen,
pipeline lanes (maybe / to-apply / applied), a per-job workspace for
recruiter outreach and company research, and a second door into Notion
besides GitHub checkboxes. Architecture keeps DECISIONS #1 intact: no
servers. `docs/platform/index.html` is one self-contained page on GitHub
Pages; it reads the committed `state/*.json` from raw.githubusercontent
(public, no auth) so every crawl auto-refreshes the site. Writes use two
paths: track/applied buttons fire a `repository_dispatch` handled by the
`web-actions` workflow (the same `record_applied` path as checkboxes, so
Notion stays consistent), and workspace data (notes, outreach links,
maybe-lane) commits to `state/web_state.json` through the contents API with
a fine-grained PAT the user pastes once (localStorage; read-only without
it, with a localStorage fallback so nothing is lost). Trade-off noted in
the app: the repo is public, so workspace notes are public — flip the repo
private (losing free Pages) if that ever outweighs convenience.

## 23. Public repo ⇒ zero secrets in the frontend; GitHub login is the auth

Victor (correctly) refused to paste a token into a site backed by a public
repo. Two changes. First, the write path is now tokenless by default: the
platform's track/applied buttons open a prefilled GitHub issue
(`save <id>` / `applied <url>`) that he submits while logged into GitHub —
identity comes from GitHub itself, the applied-sync workflow processes it
and auto-closes the issue. Second, and independently overdue: the event
handler and workflow now obey **only the repo owner** (`github.actor ==
github.repository_owner` plus a sender check in code). Before this, any
GitHub account could comment `applied <url>` / `track <ats> <token>` on the
public repo and the radar would have obeyed — sharing the site URL is now
safe by construction; strangers get a read-only view. The optional PAT path
remains for instant one-click writes and cross-device notes (fine-grained,
single-repo, Contents-only, localStorage), with its blast radius and the
web_state.json-is-public trade-off documented in the app's Settings.
Checkbox toggling was already safe: GitHub requires write access to edit a
bot-authored issue body, and the reconcile sweep only trusts labeled issues
(strangers can't apply labels).

## 24. Automatic writes without frontend secrets: GitHub OAuth via a Vercel micro-backend

Victor wants one-click automatic writes but zero tokens in the frontend or
his browser's hands. Resolution: a six-function Vercel backend (webapp/)
serves the same platform page and adds "Sign in with GitHub" — the OAuth
code flow runs server-side, the user's GitHub token is sealed into an
httpOnly AES-256-GCM cookie (page JS can never read it), and the only
secrets (OAuth client id/secret + session key) live in Vercel's encrypted
env store, never in git. Writes go through /api/action → repository_dispatch
with the signed-in user's own token; the backend and the radar both enforce
owner-only, and non-owner sign-ins get a read-only view — GitHub would
refuse their tokens anyway (public_repo scope on a repo they can't push to).
The GitHub Pages copy of the same file self-detects the missing backend and
falls back to the tokenless prefilled-issue flow. webapp/index.html is the
canonical frontend; docs/platform/index.html is a straight copy — edit the
former, `cp` to the latter. Deploy is via the Claude↔Vercel connector once
Victor grants it project-create access; setup needs three env vars and a
GitHub OAuth app only he can create.

## 25. Multi-user = fork-per-person, never shared tenancy (2026-07-11)

Victor asked that other people's tracking never touch his Notion. It already
can't — his token lives only in his repo secrets/Vercel env, and every write
path (workflow condition, Python handler, Vercel backend) obeys only the repo
owner; visitors are read-only. So multi-user support is fork-per-person: a
fork gets its own Actions crawler, state, secrets, Pages site, and (only if
its owner connects one) its own Notion — zero shared state by construction.
Made the code fork-portable: the frontend derives owner/repo from the
<you>.github.io/<repo> URL (and default branch from the GitHub API), the
Vercel backend reads RADAR_OWNER/RADAR_REPO/RADAR_BRANCH/CANON_HOST env
overrides plus a new /api/config endpoint, personal outreach-template info
collapsed to a one-line ME constant, and docs/FORKING.md walks a friend
through the whole setup. Victor's live Vercel deployment predates this patch
(identical behavior for his instance; next webapp deploy syncs it).

The full signed-in flow was verified live this session: OAuth sign-in as
@VictorJimenez3 (GitHub's authorize form rejects synthetic clicks — automation
must submit the form with the authorize button's name/value), passkey
confirmation by Victor, then a one-click track from the platform → 202 →
repository_dispatch → web-actions workflow.

## 26. Email autopilot: high-precision patterns, forward-only, inbox is truth (2026-07-13)
The tracker now maintains its own Notion Stage from the inbox: the email
watcher classifies each application-lifecycle email (confirmation / OA /
interview / rejection) and patches the matching entry's stage, plus a
dead-application auto-close after N days of silence. Design guardrails:
- **Precision over recall.** Only unambiguous language transitions a stage
  (e.g. rejection requires "unfortunately", "move forward with other
  candidates", "regret to inform" — not the mere word "application"). A
  missed email costs nothing (the next run or a manual edit catches it); a
  false Rejected in Notion is expensive. Order matters: a post-interview
  rejection is a rejection, and OA is checked before the generic word
  "interview".
- **Forward-only.** STAGE_ORDER ranks stages; a transition only applies if it
  moves strictly forward, so a late "interview" email after a "rejected" is
  ignored. No regressions, ever.
- **Responses match against applied, not the shortlist.** An OA/interview/
  rejection is a reply to something already submitted, so it's matched only
  against `applied` entries (reusing the same token-overlap matcher, ≥0.5).
- **Notion stays authoritative-compatible.** Every target status is validated
  against the live Stage options before patching (the API can't create
  options); an unknown option is skipped with a log line, never a failed
  write. Response-bearing stages also stamp the existing "Response date"
  property. All verified against the live "2026 Applications" schema.
- **Auto-close is conservative.** Default 45 days (configurable), and only for
  entries still at "applied" with no recorded response — anything that got an
  OA/interview/rejection already has a real outcome and is never touched.

## 27. Two doors, both permanent: Pages and Vercel co-exist (2026-07-13)

The platform deliberately has two live URLs and both stay:

- **GitHub Pages** (`victorjimenez3.github.io/fable-job-search/platform/`) —
  free forever, zero infrastructure, works for every fork automatically the
  moment they enable Pages. Writes fall back to the tokenless
  prefilled-issue flow. This is the *universal* door and the fork default.
- **Vercel** (`job-radar-vmj-8946s-projects.vercel.app`) — same
  `webapp/index.html` plus the `api/` OAuth backend. Sign in with GitHub
  once → every click writes instantly with zero prompts. This is the
  *daily-driver* door for the owner ("log in, then seamless").

They are byte-identical frontends (`docs/platform/index.html` is a copy of
`webapp/index.html`); the page detects at runtime whether a backend exists
(`/api/me` → 401 = backend, 404 = Pages) and picks the best write path. So
there is nothing to keep consistent beyond the `cp`. README lists Vercel
first for daily use, Pages as the no-setup fallback. Killing either would
lose something real: killing Pages breaks forks-for-free; killing Vercel
breaks seamless writes.

## 28. Job list ordering: speed is a first-class axis (2026-07-13)

Every job now shows its posting age, and the Jobs tab has a "newest first"
sort next to "best match". `posted_at` (ATS/aggregator-reported, 99.7%
coverage) is preferred over `first_seen` (crawler discovery time) — the label
tooltip says which one you're seeing. Rationale: the whole system is built on
apply-within-24h; a sort that buries a 3-hour-old 70-score role under a
9-day-old 90-score role hides exactly the roles where speed still matters.

## 29. Personal documents never enter the public repo: `CV/` is local-only (2026-07-13)

Victor keeps his CV sources (`CV/*.tex`, PDFs, templates) inside the working
tree for the future auto-tailoring feature, but the repo is public — so
`CV/` is gitignored, permanently. Resume tailoring will therefore run where
the files are: on the Mac companion (local Ollama), writing draft picks into
a local review file. Nothing derived from the CV (bullets, tailored output,
even filenames) should ever be committed. If any CV-derived state must sync
across machines someday, it goes through Notion or a private gist — never
this repo.

## 30. Quality pass: the LLM adjusts, never deletes; the Shams rule outranks the LLM (2026-07-13)

`radar/quality.py` (runs in enrich, i.e. on the Mac's free local model)
revalidates the jobs Victor actually sees: HTTP liveness first (404/410 or
"no longer accepting applications" → `closed_at` + `alert_ok=False`, which
removes it from every surface at once), then one strict-JSON LLM verdict per
posting (`years_required` / `new_grad` / `role_family`). Guardrails:

- **Adjust, don't delete.** A verified not-new-grad or non-technical role
  gets a score penalty and loses alert eligibility, with the reason appended
  to `score_reasons` — the record and the audit trail stay.
- **The Shams rule outranks the LLM.** A marquee company's role is never
  alert-suppressed by a verdict (the verdict is stored as information, and
  the penalty still informs ranking). One missed Anthropic alert costs more
  than ten stale ones.
- **Verdicts are cached and re-applied.** Each job costs at most 2
  fetch+LLM attempts ever (`rec["quality"]`); `reapply()` restores the
  penalty after every re-score, keyed to the reason line so it can't
  compound on jobs the re-score didn't touch.
- **Budgeted and targeted.** ~15 verifications per 2-hour cycle, aggregator
  links (jobright/simplify) first — their labels are least reliable and
  their links go stale, while direct-ATS jobs are re-confirmed alive every
  poll. JS-shell hosts (Workday/Eightfold/Oracle) are skipped, not burned.
- **"Unclear" never suppresses.** A page we can't read or a verdict we
  can't parse leaves the job exactly as the rubric scored it.

Amended after the first live cycle (2026-07-14), which found 3 dead
postings and a mislabeled-senior Netflix role but exposed three gaps:
- **The budget caps attempts, not successes** — unreadable pages had let
  the loop run 131 fetches to land 15 verdicts. Default is now 25 attempts.
- **The house rule outranks the LLM's strictness too**: a verified
  1–2-years posting takes −10 and stays visible (the hard gate is 3+ yrs;
  a new grad should still see those), instead of being alert-suppressed.
- **Push races resolve by cache-merge, not git merge.** An enrich cycle
  takes minutes, a CI crawl lands mid-cycle, and both sides regenerate
  jobs.json + docs wholesale — `git pull --rebase` conflicts and used to
  wedge the clone mid-rebase. run.sh now self-heals on entry (abort any
  in-progress rebase) and recovers from a rejected push by copying only the
  LLM caches (quality verdicts, culture dossiers — dict-additive) onto a
  fresh `reset --hard`, then re-running a zero-limit enrich to rebuild
  effects and docs without new LLM calls (`scripts/mac-companion/merge_state.py`).


## 31. Field fit and seniority outrank the Shams rule (2026-07-16)

The Shams rule (#19) let any marquee posting alert once it passed the thin
hard gates — and the board flooded with roles Victor can't use: 25 Anthropic
Safeguards/policy roles, OpenAI Trust & Safety and Legal engineering, Netflix
L5s, "Software Engineer 3"s (only roman III/IV were gated). Meanwhile his
inbox trust eroded — the cried-wolf effect meant real fits sat unopened.

Rules v2 (`radar/score.py`), all title-scoped because ATS descriptions are
blank in state, all demote-don't-delete:

- **`OFF_FIELD_RE`** — safeguards / trust & safety / policy / sales /
  marketing / PM / support / recruiting / etc. titles lose alert
  eligibility on *every* path, marquee included. Dashboard only, reason
  logged ("off-field title (dashboard only)").
- **`MIDLEVEL_RE`** — II / L4 / "Engineer 2" / mid-level → dashboard only.
  `SENIOR_RE` now hard-gates numeric levels (Engineer 3+, L5+, Level 3+)
  and "Leader" alongside senior/staff/III/IV.
- **`quality.reapply()` may suppress marquee alerts** — the `not marquee`
  guard is gone. The Shams rule now bypasses exactly one thing: the
  new-grad-wording requirement. Amends #19 and #30; the reasoning that "one
  missed Anthropic alert costs more than ten stale ones" broke down when the
  stale ones hit dozens per week and were verifiably off-field or senior.
- **`FEEDBACK_STOPWORDS`** — the taste model was learning off-field tokens
  from tracked applications (business:3, product:4, marketing:2 in
  state/feedback.json) and boosting exactly the roles being demoted.
  Filtered symmetrically in `_title_tokens`, so learning stops AND stale
  entries go inert at read time; `repair-feedback` cleans the file
  cosmetically (documented repair).

## 32. Priority sectors + re-gate on rules bump (2026-07-16)

**The WHOOP lesson:** WHOOP — sensors, medtech, squarely Victor's field —
was seeded and polled from day one, yet never alerted: not marquee, and
Greenhouse postings carry no description, so new-grad evidence could never
appear. Precision-first gating silently starved the best-fit companies.

- **`priority_sectors: [healthtech]`** (profile.yaml): a strong engineering
  title (role bucket, excluding bare "<anything> Analyst" — measured: it
  admits Patient Relations / Retirement Benefits Analysts) at a
  priority-sector company is alert-eligible without new-grad wording.
  Off-field/mid-level demotions and LLM verdicts still apply on top.
- **marquee_companies += WHOOP, Oura, Dexcom, Abbott** — safe now that
  marquee no longer bypasses field fit. Keep `S.marquee` in
  webapp/index.html (both copies) in sync, as ever.
- **`regate()`** (`radar/score.py`, runs at the top of every crawl): stored
  jobs whose `rules_v` predates `score.RULES_VERSION` are re-gated in place
  — alert_ok flips both ways, reason appended ("re-gate v2: …"), closed
  jobs never resurrected, cached quality verdicts re-applied last so LLM
  suppressions always win. Rules changes now reach the ~3,100 already-open
  alert records instead of only future crawls; the first post-bump crawl
  commits a large one-time diff (every record gains `rules_v` /
  `explicit_new_grad`). Measured on 2026-07-16 state: 261 demoted, 95
  promoted, 0 closed re-opened.

## 33. Pasted-JD verdicts: the human supplies what the fetcher can't (2026-07-16)

SPA hosts (Workday/Eightfold/Oracle) and bot-walled postings can't be
fetched, so their quality verdicts never happen. The platform's Role-fit tab
now has a paste box: the JD lands in `state/web_state.json` via the existing
web-state path (truncated to 6 KB; the UI states plainly that the repo is
public), and the next enrich cycle grades it with `quality.verify_pasted()`
— same prompt, verdict stored with `source: "pasted"` plus a `jd_sha` hash
so an unchanged paste never costs a second LLM call. A pasted verdict
overwrites a fetched one (fresher, human-supplied text). Enrich reads
web_state.json but never writes it — the webapp owns that file.

## 34. SPA postings read via their JSON APIs; glyph records scrubbed (2026-07-16)

Workday/Oracle/Eightfold postings are JS shells — a plain GET returns no
text, so the quality pass skipped them, which exempted ~480 alert-worthy
jobs (109 direct-Workday alerts plus every simplify link pointing at a
Workday tenant) from new-grad/role-fit verification. `fetch_posting_spa()`
(radar/quality.py) now calls the same JSON endpoints their own frontends
use: Workday `wday/cxs/{tenant}/{site}/job/...`, Oracle ORC
`recruitingCEJobRequisitionDetails` (empty `items` = requisition gone =
closed), Eightfold `api/apply/v2/jobs/{id}` with the careers domain looked
up from the registry. Failure modes stay conservative: any error is
`alive=None` ("can't tell", never closes anything), capped at the usual 2
attempts before "unclear" (which never suppresses). Built in a sandbox
that couldn't reach ATS hosts — the first live cycle (Mac companion or CI
enrich) is the real validation; the paste-in box (#33) remains the manual
fallback.

Also: jobright's parser now drops continuation rows it can't resolve to an
employer, and `scrub_glyph_companies()` runs every crawl — the 101 stored
records with company `"↳"` (pre-continuation-fix parses, all alert_ok,
unidentifiable, and duplicated under their real employers by later crawls)
are removed rather than demoted. The adjust-don't-delete rule (#30) is for
jobs Victor might act on; a record whose employer is a glyph isn't one.

## 35. The crawl scrapes posting text; facts are extracted without an LLM (2026-07-17)

Two days of live evidence (llm_note count: 0 across 8,392 records; newest
quality verdict 47h stale) confirmed the LLM layer only runs when the Mac
happens to be awake — no ANTHROPIC_API_KEY or LLM_* secrets exist in
Actions. Everything the LLM was trusted with was therefore mostly not
happening, while Victor manually opened postings to answer two questions
the radar should answer: *does it sponsor visas* and *how many years does
it really want*. Fix: stop gating the basics on an LLM.

- **Descriptions at the source:** Greenhouse is fetched with `content=true`
  and Ashby's `descriptionPlain/HTML` is kept (Lever already had text), so
  the description hard gates (3+ yrs, clearance) fire at intake again.
- **`radar/posting.py`** — regex-only extraction of `sponsorship`
  (yes/no/unknown + the matched phrase), `years_min` (digit and word
  numbers, ranges take the floor, first-match-wins ordered by signal
  strength) and `intern_counts`. Stored as `rec["posting"]`, shown in the
  platform (row tags + a "Posting facts" card) and in alert-issue lines.
- **`scrape_pass()` runs inside every crawl** (cloud, ~30 min, zero keys):
  free inline analysis for ATS-provided text, then a budgeted fetch
  (`RADAR_SCRAPE_LIMIT`, default 20/run ≈ 960/day; `RADAR_SCRAPE_DISABLE`
  to kill) for new alert-eligible jobs and the stored alert-worthy backlog,
  using the same fetchers as the quality pass (JSON APIs for SPA hosts).
  Dead links close the job, crawl-side now, not just at enrich.
- **Effects are demote-only** and survive re-scores/re-gates via
  `posting.reapply` (mirrors quality.reapply): scraped `years_min >= 3` →
  dashboard only; `sponsorship == "no"` demotes **only when**
  `candidate.needs_sponsorship: true` in profile.yaml (default false —
  informational either way).
- The LLM quality pass still layers judgment on top when a provider
  exists, and now stores these deterministic facts from its fetched or
  pasted text too — so a Mac cycle or future cloud key enriches, but
  nothing depends on it.

## 36. Candidate-first platform flow + title-led role gates (2026-07-18)

The platform had the underlying data but made candidates work too hard to
use it: no role-family selector, sponsorship/experience facts disappeared
when they were unknown, job titles skipped the workspace and opened the
posting directly, and applying/tracking required too many separate clicks.
At the same time, description text was allowed to establish field fit. That
made company boilerplate such as "we build AI software" promote unrelated
titles at marquee companies (Safety Editor, Biology Research Associate,
Shipping & Receiving Associate) into the alert feed.

- **Rules v3 is title-led for role eligibility.** Description text may still
  establish entry-level evidence, years, clearance, and other posting facts,
  but cannot turn a non-technical title into AI/SWE/DS. Generic analyst and
  recognized off-field titles are demoted to dashboard-only rather than
  deleted; truly unrelated description-only matches fail the field gate.
  The data-science title bucket no longer treats every bare "Analyst" as DS.
- **The Jobs view filters the decisions candidates actually make:** role
  family, visa sponsorship status, experience requirement, sector, score,
  pipeline status, and sort order. Filters persist per browser and clearly
  distinguish "not stated" from "not analyzed"; unknown is never presented
  as a positive sponsorship claim.
- **Job titles open a decision-first workspace.** Fit & eligibility is the
  first tab, with role family, sponsorship, years, location, salary, score,
  and age above company research. A separate primary button opens the actual
  application so candidates can inspect the evidence before leaving.
- **Applying is shorter but remains human-controlled.** `open application`
  opens the employer link and, only when an authenticated instant-write path
  exists, quietly saves an untracked role to **To apply**. It never claims an
  application was submitted; `mark applied` remains explicit. Track/applied
  actions are idempotent to prevent duplicate local pipeline records.

Measured against production state before release: rules v3 reduced 3,250
current alert records to about 2,600, demoting roughly 650 false positives.
The normal `regate()` migration applies this on the next crawl; generated
state is not edited by hand.

## 37. ChemE is a separate internship-first profile, not a filter on the tech board (2026-07-18)

Chemical Engineering internships have different eligibility evidence, role
families, employers, search terms, and scoring weights from new-grad software
roles. Treating ChemE as another UI filter would mix discovery state and taste
feedback and make both boards harder to trust. The dedicated
`claude/cheme-intern-radar` branch therefore owns its profile, generated job
state, feedback, dashboard, and profile-tagged culture data. It retains the
same tested engine and historical state migrations, but a ChemE crawl re-gates
open records under internship-first rules instead of hand-rewriting generated
files.

## 38. Two production boards, one repository and one Notion tracker (2026-07-18)

The existing new-grad board remains the primary Vercel project and production
branch. ChemE is deployed independently at `job-radar-cheme.vercel.app`, reads
`claude/cheme-intern-radar`, and uses a `cheme` profile marker plus dedicated
GitHub labels so actions, issue edits, and comments reach the correct branch.
This avoids one site's deployment or pipeline state overwriting the other.

GitHub scheduled workflows are loaded only from the repository's default
branch, so that branch contains small `cheme-*` orchestrators which check out
and commit back to the ChemE branch. The ChemE board starts in tokenless/PAT
mode because the existing GitHub OAuth app has one callback URL; it can receive
its own OAuth app later without changing the architecture. Both boards use the
same repository-level `NOTION_TOKEN` and the same Applications database by
design. Separate board state does not mean duplicate Notion state.

## 39. AI is a bounded evidence processor, not an always-on judge (2026-07-18)

Four free NVIDIA endpoints are useful capacity, but their quotas are unknown
and live probes showed real endpoint instability (Kimi auth succeeded then its
model returned 404; DeepSeek later returned a transient 500). Blind
round-robin would both waste quota and make output quality random. The shared
LLM entrypoint therefore routes by task, tries at most two healthy providers,
retries a transient response once, cools unhealthy endpoints, validates task
schemas before accepting an answer, and records only secret-free operational
telemetry. Main and ChemE have separate conservative nightly budgets; named
keys never enter the 30-minute crawl. Explicit user input and actionable jobs
outrank background backlog. Local Ollama remains the bulk lane.

The same evidence boundary applies to company research. Model memory is not a
source: the crawler captures short relevant excerpts from official postings it
already fetches, synthesis must cite valid source IDs, unchanged evidence is
cached, and missing facts remain `Not confirmed`. The old `source: est.` culture
rows are still visible for continuity but cannot affect score; only the
human-curated seed can move ranking. AI failure always degrades to the existing
deterministic system.

## 40. Tracker stages flow both ways; Google Sheets is a selectable backend (2026-07-18)

Calling Notion the source of truth while only pushing to it was misleading:
manual status changes never reached the platform, and the UI collapsed every
advanced stage into To apply. Reconciliation now reads statuses back by the
already-owned Notion page ID (never fuzzy company/title matching), and the UI
has separate Applied/OA/Interview/Rejected/Closed states plus an Interview
workspace.

Tracking is selected with `TRACKER_BACKEND`, default `notion`. The
`google_sheets` adapter uses stable Job Radar IDs for upsert/readback so people
in Google Workspace can use a normal Sheet without a Notion account. GitHub
Actions requires an OAuth refresh token for unattended access, so code ships
ready while activation remains an explicit user authorization step. Main and
ChemE may share one tracker without cross-board corruption because both Notion
and Sheets updates match stable IDs, not company names.

## 47. New-grad-first technical role and leadership-program focus (2026-07-19)

Victor's highest-priority filter is now verified new-grad or early-career fit,
not employer prestige, aggregator presence, salary, or healthtech alone. Alert
eligibility therefore requires explicit new-grad/early-career evidence or a
technical/data graduate, rotational, or leadership program. A required floor of
1+ years is dashboard-only; 0-2 years remains compatible with new-grad hiring.

Among eligible roles, AI/ML and data science lead, followed by general software
engineering, then data engineering and systems. Marquee employers receive
an explicit competitive label and a small secondary bonus, never a gate bypass.
Technical program matches receive their own reason and bonus so opportunities
such as Johnson & Johnson's Technology Leadership Development Program and
Merck's technology/emerging-talent tracks are visible even when their titles do
not say "software engineer." Generic finance, sales, HR, and other off-field
leadership programs stay dashboard-only.
# 49. Posting evidence and degree mismatch are first-class ranking inputs (2026-07-19)

Full posting text is attempted through public ATS JSON endpoints (Greenhouse,
Ashby, Lever, Workday, Oracle, and Eightfold) before generic HTML. If a page is
blocked, empty, or only a JavaScript shell, the job records `requirements
unverified` and the UI says why. Deterministic extraction now identifies required
experience and master's/PhD degrees; positive experience floors receive large
auditable penalties, and degrees above the candidate's bachelor's profile receive
an even larger penalty while remaining visible for review. Preferred degrees do
not trigger the mismatch.

# 50. Full-board score rebuild and visible score version (2026-07-20)

Changing the role weights or scoring equation must affect existing active
postings, not only newly crawled jobs. Every crawl now rebuilds all active
stored scores before publishing `state/jobs.json` and generated dashboard
outputs; `rescore` remains the manual repair command. Records carry
`score_version`, and the platform's job drawer displays that version beside
the score and the auditable reason list.

## 51. Source coverage, notification delivery, and in-house tracking (2026-07-20)

SimplifyJobs/New-Grad-Positions is treated as trusted new-grad evidence because
its maintained board is explicitly scoped to new-grad roles; SWEList currently
uses that same public feed, so a separate fragile SWEList scraper would only
duplicate ingestion. Active rows are retained for one year even when an
aggregator's timestamp is stale; stale timestamps still suppress notification
alerts. The platform now has one assigned GitHub issue per new qualifying
posting for reliable per-posting push/email notifications, plus one unassigned
master board for all-at-once browsing. The in-house Pipeline is the primary
tracker; Notion is an optional mirror and untracking creates a tombstone so
reconcile cannot silently re-add a deliberately removed role.

## 52. Ranking policy v6: new-grad first, then role and field (2026-07-20)

New-grad/early-career evidence is the dominant score component and trusted
new-grad board sources can supply that evidence when a title is terse. Within
that eligible set, AI/ML, data science, general SWE, data engineering, and
systems are ordered in that priority; health, sports, videogames, education,
AI labs, and big tech are explicit high-value sectors. Marquee-company points
remain competitive context rather than a gate bypass. Every full rebuild stamps
rules/score version 6 so existing postings receive the same equation.

## 53. Company research is a recurring web-enrichment stage (2026-07-20)

New postings now trigger bounded public-web research for the employer before
LLM synthesis. The crawler captures company/about, careers, benefits, culture,
and discovery-board excerpts, retains their URLs, and shares one dossier across
that employer's roles. The Company tab renders the plain-English overview plus
the requested employer profile table. Exact policies are only stated when
evidence supports them; otherwise the UI says `Estimated` or `None found in
research`, and deterministic crawling continues if AI or web requests fail.

## 54. Discovery provenance is part of every posting (2026-07-20)

Aggregator jobs retain a human-readable source label and board URL in
`source_url`; alerts, the dashboard, and the web drawer expose it. Zapply's
data-science/ML board joins the existing GitHub feeds, but its rows still pass
the same new-grad and role gates because the board contains some experienced
roles. EntryLevel and JobsForNewGrad were researched as possible future inputs,
but are not scraped without a stable public feed.

## 55. Codex is the default production publisher (2026-07-20)

Victor checks the live production site for changes. For rapid prototyping, Codex
may push, merge, and deploy validated requested work without an extra approval
prompt during the active task. Other AI coding agents require Victor's explicit
permission before any production write. This is documented workflow authority;
GitHub and Vercel permissions remain the technical enforcement layer.

## 56. Alert email batches supplement per-posting issues (2026-07-20)

Individual GitHub alert issues remain durable per-posting tracking surfaces but
are unassigned and silent. A six-times-daily batch workflow emails up to 15
unsent alerts at a time. Batches rank by score and then recency, normally wait
for three roles, allow a high-score urgent exception, and release a smaller
batch after 12 hours. Overflow is retained for the next interval, and empty
intervals stay quiet. The existing nightly best-of issue remains a separate
daily summary.

## 57. Backfills checkpoint and scoring maintenance is automated (2026-07-21)

The first company-research drain committed only after the entire run. A timeout
or rate limit could therefore discard every dossier synthesized earlier in that
run. Backfill cycles are now deliberately small, prioritize the highest-score
visible employers, and commit after each cycle; the next cycle starts from the
latest branch snapshot and resumes safely. Production telemetry showed GLM was
the reliable company-synthesis provider while Nemotron frequently failed schema
validation, DeepSeek was slow, and Kimi returned 404, so the backlog lane is
GLM-first with a bounded request timeout and fallback.

Scoring policy changes must affect every stored job. CI now fails on missing or
stale score coverage, and a six-hour maintenance workflow rebuilds scores from
a fresh upstream snapshot before pushing. If a crawl races the rebuild, the
maintenance attempt discards its stale temporary commit and recalculates from
the newer state rather than merging generated JSON by hand.

## 58. Hosted providers race; benchmark decides task quality (2026-07-21)

Serial provider fallback made a slow or broken free endpoint block every later
provider. Each logical AI call now starts every configured healthy endpoint at
once; the first schema-valid response wins while slower attempts finish for
telemetry. A concurrent benchmark workflow tests the real company-research and
posting-quality schemas and records the fastest valid provider per task, so the
documented order is a measured tie-break rather than an artificial serial
queue.

## 59. Generated state publishes before idempotent delivery (2026-07-21)

Concurrent writers routinely change `state/*.json` and generated docs, so a
generic `git pull --rebase` is neither a reliable retry nor a safe merge
strategy. The crawl now rebuilds from the newest production snapshot when its
push loses a race; it makes no external GitHub writes until that state commit
succeeds. A separate delivery command then upserts tracking issues using the
embedded `<!--radar:<job-id>-->` marker (including closed issues) and refreshes
the master board. This makes delivery replay-safe without turning individual
tracking issues back into email notifications.

Cloud enrichment uses the complementary rule: its LLM quality, culture, company
research, and usage results are additive evidence caches. On a rejected push it
resets to current production, merges only those caches, and runs deterministic
`rescore` to regenerate derived jobs/docs. Neither path force-pushes, silently
drops production state, or attempts to text-merge generated JSON.

## 60. Dossier backlog uses quota-aware parallel work (2026-07-21)

Company dossiers are independent per employer. The long-running backfill now
starts a bounded concurrent batch instead of waiting for one 2,200-token
response at a time. The global request budget remains authoritative; each
logical task races the configured API providers and uses the first
schema-valid response. Provider failures are circuit-broken with exponential
cooldowns, so 429s and timeouts stop consuming subsequent company slots while
recovered or alternate providers can take the work.

## 61. Backfill traffic is smoothly paced below provider quota (2026-07-22)

The configured provider allowance is an upper bound, not a reason to send a
burst. The dossier backfill now uses a single 30-RPM gate across every actual
HTTP request, including retries and simultaneous model-race candidates. It
therefore spaces sends two seconds apart while still working continuously;
provider-specific circuit breakers handle outages without turning them into a
tight retry loop.

## 62. Manual role capture belongs in Pipeline, not the alert feed (2026-07-22)

Jobs discovered outside the radar still need one-click capture without a
separate Notion chore. The Pipeline tab therefore accepts a company, role,
live posting URL, and optional location from the authenticated owner and
dispatches it through the same saved-stage/Notion sync path as tracked radar
roles. The handler derives the normal stable job ID, makes repeated URL saves
idempotent, and stores a visible `manual_added` marker. Manual items are forced
dashboard-only (`alert_ok=false`, `explicit_new_grad=false`) so they never
become fabricated new-grad alerts or alter alert delivery; an already-crawled
posting retains its existing authoritative score and provenance.

## 63. Multi-board employers are explicit coverage, not one guessed feed (2026-07-22)

Some employers partition recruiting by business unit. Fanatics currently uses
separate official Greenhouse boards for corporate, Betting & Gaming, Commerce,
and Collectibles, so treating its Oracle board or a single Greenhouse token as
the whole employer silently misses openings. Curated registry entries may
therefore share the same employer name and sector while polling distinct,
verified ATS tokens. Greenhouse records retain their official board URL as
discovery provenance. If a user manually captures a role before the crawl sees
the same stable company/title/location identity, official ATS data replaces the
manual placeholder while preserving its Pipeline/Notion tracking marker; this
gains real description-based gates without fabricating new-grad evidence.

## 64. Delivery is bounded by the current alert window; early-career is a label, not a gate bypass (2026-07-24)

The persistent master board and silent one-issue-per-alert surfaces remain the
delivery contract, but delivery must not get slower forever as historic issues
accumulate. Per-posting idempotency now scans GitHub only from the oldest alert
in the replay window, while master-board comments are rendered then patched
only when their text changed; independent comment updates use modest bounded
parallelism and log the number of writes. The durable embedded job marker still
protects the post-then-crash case, so this is a scalability improvement rather
than a shortcut around correctness.

Some technical roles state no experience floor without actually claiming to be
new-grad. They receive a visible/filterable `early-career possible` label only
when they pass the target-role and seniority checks; it never contributes
new-grad evidence, changes the score, or permits an alert. Every record is
rebuilt under rules version 7 to carry the auditable classification.

Company-research provider/schema failures are retained as retryable evidence
records, with per-company exponential backoff capped at six hours. New evidence
clears that wait immediately. Backfill checkpoints now report ready, pending,
retry-waiting, and error counts, so a temporary provider outage cannot look
like finished research or hammer one broken endpoint.

## 65. On-demand company research is owner-only and asynchronous (2026-07-24)

The Company drawer lets Victor, while signed in through the platform's sealed
owner OAuth session, request a fresh research pass for that employer. The
Vercel endpoint only dispatches a stable job ID after the existing owner check;
the GitHub Actions worker receives provider credentials as secrets, captures
fresh public company/careers/benefits evidence, and synthesizes one dossier.
Visitors, Pages users, and browser PAT flows have no button and cannot invoke
the action, so no public page can consume Victor's API quota.

The request returns immediately and the drawer tells the owner to refresh in
roughly 1–3 minutes. This includes Actions queue/startup plus the normally
20–75-second hosted synthesis. To make a click-through session feel fast, the
opened employer is processed first and the same owner request warms up to four
distinct, not-yet-ready companies from the current Jobs ordering concurrently.
The workflow records retryable provider failure rather than making the browser
wait or claiming a result it did not obtain.

## 66. The company-research backlog uses a continuous relay until caught up (2026-07-24)

Company dossier work is a finite but long-running queue, so a six-hour gap
after a short worker exit wastes available provider capacity and leaves already
captured evidence visibly unsynthesized. The Actions backfill is therefore
scheduled every 30 minutes while retaining one shared concurrency group: one
worker may run and only the newest relay may wait. This prevents overlapping
writers or an unbounded Actions queue, while promptly resuming after an empty
batch, a provider cooldown, or the GitHub job limit.

The source-collection stage and synthesis stage share the same owner-interest
order: saved/applied or web-tracked roles first, then alert-worthy roles, then
score and freshness. This relies only on explicit persisted interest, not a
guess about an arbitrary visitor's next click. Twelve bounded concurrent
dossiers keep the existing 30-RPM global request gate busy during provider
latency; the gate, circuit breakers, and per-company exponential retry remain
the cost and reliability limits.

## 67. Resume intelligence is owner-first and CLI-native (2026-07-30)

The resume feature must meet Victor's quality bar before it becomes a
multi-user service. The public radar therefore does not receive CV content,
provider credentials, or generated resume artifacts. `scripts/resume_studio.py`
runs on Victor's Mac, reads the ignored `CV/` directory and the local job
snapshot, and writes prompts, drafts, PDFs, and review reports beneath
`CV/.resume_studio/`.

The first slice has two modes. Strict mode uses the existing human-approved
TLDP one-page artifact and performs deterministic rendering checks. Frontier
mode invokes the installed first-party Codex and Claude Code CLIs through their
local authenticated sessions, runs independent drafts, synthesizes them, and
then uses a fresh fixed reviewer pass. API-key environment variables are
removed from those subprocesses so the owner workflow cannot silently switch
to billable API traffic. Ollama remains an optional radar-enrichment fallback,
not the required writer or reviewer for resume work.

The reviewer returns observations but cannot set its own score. The harness
owns the versioned rubric, hard layout/fact checks, point weights, and
readiness calculation. This preserves human control while preventing a
generation prompt or model from weakening its test. Future multi-user support
may offer private local agents, official provider/API adapters, or another
isolated compute path, but it must not route other users through Victor's
subscription sessions.

## 68. TLDP is the visual baseline and employer headings are company-first (2026-07-31)

`CV/tldp_resume.tex` and its one-page PDF are the baseline because they are
Victor's actual TLDP application materials, not because “TLDP” is a generic
resume style. Resume Studio preserves that baseline's typography, spacing,
hierarchy, density, and owner header. Employer entries render the company on
the first line and the role on the second; Education remains school-first.

Strict mode uses that baseline with deterministic checks. Frontier mode uses it
as the layout shell while selecting target-specific evidence from the local
CV source bank. For a Johnson & Johnson target, TICC is excluded unless the
posting makes it relevant; this is a target decision, not a global deletion.
When only one authenticated frontier CLI is usable, the harness skips a
redundant same-provider synthesis call and reports that fact. Reports include
Codex's emitted token usage and explicitly mark totals incomplete when a CLI
does not provide a usage footer.

## 69. Resume Studio renders plans through `CV/resume.tex`; models never author the document (2026-07-31)

Decision #68 incorrectly treated the TLDP artifact as the generic rendering
baseline. Victor clarified that the existing general `CV/resume.tex` / `.pdf`
is the canonical format and that the methodology, example résumés, and master
CV are the content system. TLDP remains one target application artifact.

Resume Studio therefore removes complete-LaTeX generation from the provider
schema. Source-only mode selects source IDs and copies existing headings and
bullets verbatim. Enhancement mode may revise selected bullet text while
retaining a source ID, but a deterministic renderer owns the document and
copies the complete header, education, skills, preamble, margins, typography,
and spacing from `CV/resume.tex`. Employer entries use the existing
`\resumeSubheading` macro with company first and role second.

Formatting is a hard test, not a prompt preference. Generated files must have
an identical canonical prefix, no model-supplied layout commands, no font-size
increase, and no more than a 5% reduction; the current renderer makes a 0%
change. One page is insufficient by itself: the visible content must reach
within 24 points of the canonical resume's bottom-most content, preventing a
sparse one-pager from passing the fixed reviewer.

## 70. Ranking needs uncapped utility before a calibrated 0–100 display score (2026-07-31)

The additive scorer's final `min(100, ...)` compresses distinct top roles into
the same result and makes it difficult to tell a great goal-company opening
from the best possible opening at that company. NVIDIA and comparable genuine
goals must still be able to earn 100; the correction is not to suppress them,
but to let posting-specific evidence distribute excellent roles through the
90s and reserve 100 for combinations that actually reach it.

The future scorer will therefore reason in uncapped internal utility before a
versioned mapping to the displayed 0–100 range. Exceptional strength in one
dimension may partly compensate for weakness elsewhere—Victor's model is that
a dimension can effectively contribute "120" rather than disappearing at its
nominal ceiling. This compensation does not cross hard eligibility, seniority,
location, or field-fit gates.

This is a general scoring property, not a collection of employer exceptions.
Company momentum, compensation, technical intensity, role quality, learning,
mission, and prestige require distinct, auditable evidence; health affiliation
alone cannot make an otherwise ordinary small employer elite. Conversely, an
exceptional non-health role may outrank a health role without requiring a
Netflix-specific or other hand-tuned rule. Detailed implementation and
calibration acceptance criteria live in `ROADMAP.md`; behavior does not change
until the scorer, migration, reason strings, and golden regression fixtures
ship together under a new rules version.

## 71. Score v8 ships as fixed utility calibration, not percentile ranking (2026-07-31)

Rules version 8 implements decision #70. Each job now retains an uncapped raw
utility, a pre-adjustment calibrated score, named dimension totals, and the
existing reason ledger. The display mapping is a fixed monotonic piecewise
curve; it does not inspect the current job population, manufacture winners, or
move when the feed changes.

New-grad eligibility remains the dominant compensable dimension. Explicit goal
companies receive a profile-declared signal, while generic cited company
research can add technical reputation, scale, pace, and technical-work utility.
Posting wording and continuous compensation signals create role-level spread.
Health/sector preference uses diminishing influence so mission cannot carry an
otherwise ordinary employer to the ceiling. All hard eligibility, seniority,
location, and field-fit gates continue to operate outside compensation.

The local Resume Studio projects stale v7 records through the v8 equation in
memory so its sort is current before the next crawler rebuild. Production state
is still migrated only by the normal full-score rebuild; the Studio never
hand-edits generated state.

## 72. Resume Match, evidence authority, page packing, and review are separate systems (2026-07-31)

Resume Studio builds a private evidence graph beneath `CV/.resume_studio/` from
the canonical resume, master CV, example resumes, methodology, context notes,
and experience dossiers. Explicit experience source-of-truth files outrank
resume wording. Public GitHub and Devpost records may corroborate breadth but
cannot authorize a resume claim by themselves. Enhancement bullets must cite a
known claim-authorizing evidence node.

Resume Match is a fixed pre-generation rubric: required coverage 35, preferred
coverage 20, evidence strength 20, domain relevance 10, eligibility 10, and
distinctiveness 5. Its confidence and reasons are visible, and it remains
separate from the public Radar score. Best, Newest, and Resume Match are three
explicit sorts, not one blended score.

Models propose a rich, ordered evidence portfolio rather than a fixed three-
experience/four-project layout. A deterministic compile loop removes the
lowest value-density content until the canonical one-page template fits, then
tries strong exclusions back. PDF coordinates enforce horizontal saturation;
a second compile with one ordinary bullet added must overflow to prove vertical
capacity is used. The style delta is currently 0%.

Finally, the immutable Resume Craft rubric scores target fit 30, evidence 25,
clarity 15, portfolio 20, and layout 10. Factuality, eligibility, and layout
are independent gates. A polished draft cannot average away an unsupported
claim, an ineligible role, or a failed layout.

## 73. Resume density is a cognitive portfolio constraint, not a page-filling objective (2026-08-06)

Decision #72's rich-portfolio and saturation rules produced physically full
pages with 25–30 bullets, semantic duplicates, and weak backup evidence. Resume
Studio now asks models for a selective shortlist and deterministically retains
16–20 distinct bullets across at most three experiences, three projects, and
one leadership entry. Target-aware model priority remains primary; generic
metric and technical signals are tie-breakers. Safe source backups are added
only below the minimum portfolio size.

One page, unchanged style, extractable text, and one-line bullets remain hard
layout requirements. A concise line may end before the right margin. Bottom
density and the one-extra-bullet compile are diagnostics against extreme
sparsity, not reasons to pad. LaTeX compilation failures stop packing instead
of being misclassified as overflow and causing evidence deletion.

Enhancement also preserves source scope. Qualifiers such as synthetic,
prototype, proof of concept, simulation, and demo cannot silently disappear;
an affected bullet reverts to authorized source wording and records a warning.
Historical target resumes are outputs rather than evidence-bank inputs, and
the canonical `CV/resume.tex` remains authoritative for immutable contact,
education, skills, employer-heading metadata, and dates.

## 74. Human-reference fullness and applied final review supersede the sparse shortlist (2026-08-06)

Decision #73 failed its intended outcome. The 16–20-bullet limit and 120-point
bottom-gap tolerance accepted generated resumes with 17–18 content bullets,
roughly 54 points of visible unused space, and less meaningful evidence than
either immutable human-authored reference. A passing process did not make
those artifacts usable.

Resume Studio now treats `CV/resume.pdf` and `CV/tldp_resume.pdf` as immutable
quality references as well as formatting references. The final portfolio must
contain 22–26 distinct bullets, preserve all three established experiences,
retain four complementary projects and at least one leadership entry, and end
within 24 PDF points of the general reference. Every bullet remains one visual
line. Fullness must come from additional source-grounded interview evidence,
never filler, duplicate phrasings, font reduction, or margin changes.

The adversarial model call is now a final editor rather than a post-hoc
commentator. It must return a complete corrected source-addressed plan, which
is validated, packed, rendered, and applied before the run is scored. A
complete 22+-bullet plan is not automatically expanded, so deterministic
backups cannot silently restore evidence the final editor excluded. If an
enhanced line wraps, approved source wording is restored before considering
another model call. The final editor uses medium reasoning by default while
the strategist remains high. The strategist receives the governing
methodology inline, and both calls receive authorized evidence inline so they
do not spend subscription context rereading the repository. The final editor
reviews the structured plan rather than duplicating the full LaTeX document.

The corrective Mayo case rendered 23 meaningful bullets across three
experiences, four projects, and leadership; it had zero wraps, a 2.25-point
bottom gap, unchanged style, and all factual, target-fit, evidence, clarity,
portfolio, eligibility, and layout gates passed under `resume-review-v4`.

## 75. Resume Studio runs are a durable, posting-linked private library (2026-08-07)

The local Studio must make generated work inspectable before it can be judged.
Each new run therefore snapshots the selected posting and job metadata beside
its private artifacts, assigns a company-identifiable PDF name such as
`mayo_clinic_resume_ai.pdf`, and remains addressable after another posting is
selected. A derived Resume Bank indexes current runs and legacy architecture
experiments without changing the immutable `CV/resume.pdf` or
`CV/tldp_resume.pdf` references. The UI separates creating a new run from
browsing/previewing existing runs, shows source-only versus AI-enhanced mode,
and exposes the saved posting snapshot when one exists. Failed and in-progress
runs remain visible as inspectable history; no run is overwritten by a later
selection.

## 76. Resume Studio is an editable, source-grounded workshop (2026-08-07)

The first Resume Studio generation contract was too narrow: enhanced agents
were effectively asked to tighten existing source bullets, and deterministic
packing could then restore source wording to fill the page. That made a
passing process capable of producing a weaker résumé than Victor's own
reference. Enhancement mode now permits a substantive rewrite or synthesis
from multiple authorized source bullets. Each rendered line keeps a primary
source ID, supporting source IDs, evidence IDs, and protected scope
qualifiers; models still cannot author LaTeX layout or invent facts.

Completed runs expose a local Workshop with readable line-level editing across
education, technical skills, experience, projects, and leadership. AI returns
candidate rewrites without applying them automatically. Manual saves, applied
AI candidates, and reverts append a full plan revision and render into a unique
private PDF/preview directory, leaving the original company-named run artifact
untouched. The contact header and canonical visual template remain protected.
The available local provider lanes are Codex CLI and Claude Code; a Luna lane
is optional and is not claimed when no local `luna` executable exists.

## 77. Resume Studio must prove target changes and reject near-wraps (2026-08-07)

The prior generation contract could produce a polished-looking PDF whose
content was effectively the unchanged base resume, and its geometry check
called a line with only a few points of remaining width a pass. That is not a
useful tailoring result. Every current run now receives a compact authority
dossier from the CV methodology, notes, J&J source-of-truth, experience, and
knowledge documents, plus an exact-term ATS strategy extracted from the saved
posting. Enhancement prompts may replace projects and rewrite bullets around
supported terms; unsupported terms remain explicit gaps rather than invented
claims.

Reports expose rewritten source lines, project swaps, and rendered keyword
coverage so the user can see what changed without guessing from two PDFs. The
final layout gate requires every measured bullet to be one line with at least
12pt of right-edge safety. Wrapped or near-wrapped output is rejected after
source fallback and line editing, rather than being presented as a completed
resume. This remains a content-quality gate; the canonical human PDFs and
their source files are untouched.

## 78. Resume Studio uses stable filenames and excludes TICC (2026-08-07)

Generated project headings use the compact `|` delimiter even when the source
LaTeX uses `---`. PDF preview endpoints send the actual company-identifiable
filename through `Content-Disposition`, so opening or downloading a preview
does not fall back to `resume.pdf`. TICC is permanently excluded from the
source-addressable catalog, model plans, rendered output, and workshop edits;
the local historical CV files remain unchanged.

## 79. Resume Studio queues durable modes and exposes rationale/usage (2026-08-07)

Tailoring is now a durable queue rather than a single replaceable action. Each
run has its own ID, posting snapshot, status, artifacts, and workshop history;
the UI can queue Used bullets, AI tailor, or Unrestricted AI tailor runs and
keeps them in the bank. Unrestricted means freer source synthesis and original
wording, not permission to invent facts or remove factual scope qualifiers.
The workshop embeds the original or latest revision PDF, keeps every visible
resume line editable, and shows selection rationale, editorial notes, and
provider usage. The local usage ledger reports observed Codex tokens/calls for
the current week; because the Codex CLI does not expose a Plus weekly quota,
the UI states that limitation rather than fabricating a percentage. An owner
may set `CODEX_WEEKLY_LIMIT_TOKENS` to compare against a known personal limit.

## 80. Radar v9 uses early-career uncertainty and company diversity (2026-08-07)

Explicit new-grad/early-career evidence receives a stronger deterministic
utility lift. A technical role with no stated experience floor but no explicit
new-grad proof receives a smaller `early-career possible` lift and remains
dashboard-only; it is not promoted to alert eligibility. Once a company has
three or more visible roles, the strongest raw-utility role is protected and
only weaker same-company roles receive a transparent -1/-2 diversity nudge;
raw-utility ties are untouched. The calibrated range keeps 90+ as strong while
leaving room below 100. Resume Match remains a separate CV/evidence-graph
score. The platform now formats the established rating explanation as labeled
reason rows instead of a single separator-delimited string.

## 81. Recruiter discovery uses role-aware public search links, never LinkedIn scraping (2026-08-07)

The Outreach workspace now constructs bounded Google queries for five useful
lead types: university recruiters, technical recruiters, likely hiring
managers, NJIT alumni at the company, and public hiring posts. Company names
are quoted and the role family narrows technical searches to AI/ML, data,
cloud/platform, or general software work. The browser opens these searches;
the radar does not fetch, parse, rank, or persist LinkedIn people or post
results. Saved conversations remain explicit user-added links.

## 82. Resume review and workshop migrations preserve evidence and layout (2026-08-07)

Repeated reviewer blocks for the same source entry are merged before ordinary
validation, preserving distinct source-addressed bullets while keeping one
heading and an auditable warning. Reviewer-authored, source-supported ATS
wording is rendered and offered to the deterministic margin editor before the
pipeline may restore source text; factuality and final geometry gates are
unchanged.

## 122. Confirmed applications may attach an immutable resume snapshot in Notion (2026-08-12)

Future application tracking should offer a seamless owner-confirmed action to
place the exact generated PDF used for an application into the existing Notion
`Resume` column on its application row. The action must require Victor's
explicit confirmation in Notion or the application workflow, preserve the
company-specific filename and run ID, and store an immutable/private snapshot
or durable artifact so later resume iterations cannot silently change what was
submitted. It must remain optional, owner-controlled, and auditable; generating
or tailoring a resume alone must never populate the applied resume column.

## 121. Unchained generation prefers technical evidence over low-signal RA (2026-08-12)

When Unchained generation selects a Resident Assistant/Residence Life line
only for a generic problem-solving or collaboration signal, it must compare
that line against unused verified technical project evidence. If a stronger
technical line fits or can replace it without violating the page and geometry
contracts, the RA line is removed and the replacement is recorded. This is a
generation-only preference; the moderate tailor remains free to keep
leadership when it carries the better role-specific signal.

Workshop front-matter addresses are regenerated from the current canonical
template whenever a saved draft is loaded. Existing line text and revision
notes are overlaid by stable line ID, so a renderer-index correction migrates
older private state without discarding edits or misplacing education and skills
rows. Workshop revisions remain additive and never overwrite the original run
or either human-authored reference PDF.

## 123. Resume Studio uses one cloud control plane with a private local engine (2026-08-14)

The production owner view now hosts the Resume Studio workflow in the main Job
Radar UI. Jobs rows and role drawers open directly into the same workspace,
which owns posting selection, match display, mode queueing, run status, and
resume-bank links. The mature local engine remains the safe execution boundary
for the ignored CV corpus, first-party provider sessions, LaTeX rendering,
workshop edits, and generated artifacts. A loopback bridge is allowed only
from the production Vercel doors and Pages mirror; the health response exposes
only capability metadata, not the local CV path. If the Mac is offline, the
cloud UI keeps deterministic/title-level matching and apply links available but
does not enable a fake generation path. This gives one user-facing system with
an explicit cloud control layer and a private, auditable execution fail-safe.
## 83. Official DOL sponsorship history is contextual, not a job promise (2026-08-07)

The radar now refreshes the latest quarterly U.S. Department of Labor OFLC LCA
public disclosure workbooks into a compact, committed company index. It counts
certified and certified-withdrawn H-1B, H-1B1, and E-3 cases over the covered
quarters, then conservatively matches legal-name-stripped employers and
location-qualified brand names to radar companies. Raw workbooks stay out of
the repository.

The result is deliberately a separate signal from the posting's deterministic
visa extraction. A company with historical certified cases is labeled
`likely`; a company with no matching case in the covered quarters is labeled
`no-history`; and a missing refresh is `unavailable`. None changes the score,
eligibility gate, or the candidate's `needs_sponsorship` policy. Every label
explains that company history is not evidence that this specific requisition
will sponsor or that a future petition will succeed. The official source is
the [DOL OFLC performance-data page](https://www.dol.gov/agencies/eta/foreign-labor/performance).

Semantic/vector RAG remains intentionally parked and is not part of this change.

## 84. GitHub identity can scope a private shared Google tracker (2026-08-07)

The existing Google Sheets adapter remains the owner/fork automation path, but
the Vercel platform now has a separate per-user tracker path. GitHub OAuth
authenticates identity; it does not grant Google access. A single owner-held
Google refresh token stays server-side, and the private `User Applications`
tab stores a row key of `GitHub User + Job Radar ID`. The backend filters reads
to the signed-in login and accepts only save, applied, Maybe, and archive
actions for that login. No user action commits to the public repository or
touches another user's tracker rows.

The workbook is created explicitly by `create-google-tracker`, with separate
Applications, User Applications, and Guide tabs, frozen headers, filters, and
native Google Sheets formatting. The owner must configure Google OAuth and the
Vercel/GitHub secrets; GitHub sign-in alone cannot create or authorize a Google
Sheet. The Sheet remains private, and the public Pages/tokenless path stays
owner-only. A true user-owned Google account/Sheet connection remains a later
option if shared storage becomes too large or privacy requirements change.

## 85. OAuth providers are the account system; Google Sheets is private storage (2026-08-07)

The platform now offers GitHub and Google as OAuth-only login providers. It does
not implement passwords or store provider tokens in frontend JavaScript. A user
signs in with one provider, then explicitly connects the other from the signed-in
Account center. The private `Accounts` tab stores provider-subject links and
merged-account metadata; a provider already attached elsewhere cannot be silently
reassigned. Existing tracker rows remain addressable through merged-account
aliases, preventing a linking operation from duplicating the application funnel.

The visible Google tracker follows the existing Notion Applications vocabulary
(`Company`, `Stage`, `Position`, `Apply date`, `Text`, `Job URL`, and `Location`)
with stable IDs and audit metadata beside it. A settings-style Tutorial modal is
the user-facing entry point for application workflow, account connection, tracker
behavior, and privacy boundaries. The site owner must provision the OAuth web
client and private workbook; users never need direct Sheet access.

## 86. Google OAuth provisions one user-owned tracker per connected account (2026-08-07)

The shared `User Applications` workbook was the wrong multi-user boundary for
the product goal: a user's Google sign-in must mean that their applications live
in their own Google Drive. The Vercel Google OAuth flow therefore requests
`openid email profile` plus the Sheets scope with offline access. On first Google
sign-in or explicit GitHub → Google connection, the backend creates a private
`Applications` workbook using that user's OAuth token and stores the workbook ID
plus encrypted refresh-token ciphertext in the owner-controlled private
`Accounts` registry. No new API key or OAuth client is required.

The backend chooses the Sheet from the authenticated account record, never from
browser input, and returns only that Sheet's rows. GitHub-only users can still
use repository-owner functionality where authorized, but must connect Google to
get personal Sheets storage. Existing shared-tab rows are migrated into the
owner's first personal workbook when the account can be matched, so this change
does not intentionally discard the earlier tracker funnel. The old shared tab
remains as a migration/legacy surface and is not used for new user rows.

## 87. PM roles are a dashboard-only research lane (2026-08-08)

Victor asked to let a friend use the platform for Product Manager, Technical
Product Manager, Product Owner, Project Manager, Business Analyst, UX/UI
Researcher, and Solutions Architecture new-grad searches without changing the
main radar's ranking priorities or notification trust. The implementation uses
one `pm` role bucket with weight `0`, keeps matching US postings in the board,
and forces `alert_ok=false` after all normal eligibility checks. Therefore PM
rows can be opened, filtered, saved, and applied manually, but cannot create
individual alert issues, master-board alert rows, alert batches, or RSS items.

Breadth comes from the existing SimplifyJobs New-Grad-Positions PM section and
targeted queries against the same active Workday company registry, plus a
PM-only parser for Zapply's public New-Grad-Jobs-2027 GitHub board. Zapply is
noisy globally, so only the parser's PM rows receive provisional new-grad
visibility evidence; the PM gate remains dashboard-only either way. Solutions
Architect titles are allowed into this lane only so an entry-level/new-grad
posting is visible; generic non-PM architect and manager titles remain hard
gated.

Victor also explicitly chose Google technical new-grad roles to display at
100. That is a profile-configured, auditable score override excluded for PM
roles, so the friend-facing PM lane remains low even at Google.

## 88. Public Google tracker OAuth uses per-file access (2026-08-08)

The public Vercel flow must work for arbitrary Google accounts, not only an
allowlisted development tester. The user-owned tracker only needs to create and
maintain the workbook Job Radar creates, so the OAuth request now uses Google's
least-privilege `drive.file` scope instead of the broader sensitive
`spreadsheets` scope. Google Sheets create/read/write endpoints support
`drive.file`; the backend never needs to list or access a user's other Sheets.

The required Google-side state is External + In production with `drive.file`
listed in Data Access. This is a product/privacy improvement, not a test-user
bypass: users authorize their own workbook, and Google can still apply its
basic brand-verification requirements. Existing users must consent again after
the scope change; no new client, API key, or refresh-token architecture is
needed.

## 89. Personal Google trackers cannot depend on the owner registry (2026-08-08)

Public Google sign-in previously refreshed the owner-controlled metadata
workbook before it could provision the signing-in user's workbook. An expired
or malformed owner grant therefore broke every user's callback even when that
user had just granted valid access. That owner dependency is now optional.

The user's refresh grant, Google subject, and personal Sheet ID live only in the
AES-GCM-sealed, HttpOnly session cookie and are sent back only to the Vercel
backend. The backend uses that user's token for `/api/tracker`. After a session
expires, the `drive.file` grant searches only files created or opened by this
app, validates the tracker header, and reuses the marked workbook before
creating one. This avoids duplicate Sheets without broad Drive access.

The private `Accounts` tab remains a best-effort durable cross-provider linking
and legacy-migration layer. If it is healthy, existing merge protections and
aliases still apply. If its owner token is unavailable, a user can still sign
in with Google, create or reconnect their own tracker, and use it normally. No
new API key, OAuth client, database, or user-managed secret is required.

## 90. Taste feedback and small-scale community moderation are auditable (2026-08-08)

The platform now turns saved/applied roles into an explicit, inspectable sample
for the repository owner's search preferences. Saved/applied state already
contributes the existing bounded engagement signals; the new owner-only Taste
tab explains those contributions and surfaces similar jobs as a discovery aid.
Similarity is intentionally advisory and does not replace or silently bypass
the deterministic Radar score.

Explicit role feedback uses fixed categories rather than arbitrary score edits:
company fit, role fit, both, eligibility, location, or other. Only company and
title feedback changes capped learned signals; eligibility and location feedback
is recorded for review but cannot override gates. The structured source of truth
is `state/feedback.json`, while `docs/FEEDBACK.md` is generated audit output.
Because this is a public repository, the UI labels it as an audit trail rather
than private notes, and the feature has no email delivery path.

Posting removal is a soft owner archive, not a destructive delete. After GitHub
owner authentication, an expired, filled, duplicate, or wrong posting can be
marked `manual_archived`; the marker is preserved when a future crawl refreshes
the posting and the historical record remains available.

Other users report stale postings by creating a structured GitHub issue. The
workflow takes identity from the issue author, not from user-supplied body text,
deduplicates each GitHub login per posting, and shows the owner a review item
after three distinct reporters. It comments to the owner at that threshold but
does not automatically archive anything. This manual threshold is appropriate
for the current small scale; automated moderation can be reconsidered once the
volume and false-positive rate justify it.

## 91. PM recall uses dedicated breadth plus prioritized direct backfill (2026-08-08)

The first PM lane depended on Simplify, one broad Zapply parser, and a partial
Workday query list. That left high-signal early-career PM openings on other
GitHub boards and on career sites whose search taxonomy did not use the exact
words “new grad.” The lane now ingests Jobright's dedicated Product Management
new-grad board, keeps Zapply and Simplify coverage, and fans out the requested
PM-family synonyms across Workday, Phenom, Amazon, Microsoft, Apple, and Google.

PM rows remain a dashboard-only research lane: `roles.pm` is still `0`, the
PM gate still appends an auditable dashboard-only reason and forces
`alert_ok=false`, and the Google technical new-grad `100` override still
excludes `pm`. No PM source can create an alert issue, alert batch, RSS item, or
email. To make the direct-company layer improve over time, official ATS links
from PM-source rows mark their registry entry as `pm_interest`; those entries
are prioritized for probing and for the active-company polling cap. This is a
bounded recall improvement rather than a new ranking signal.

## 92. Victor's owner tracker is Notion-first with an explicit Sheets mirror (2026-08-08)

The repository owner's GitHub workflow already treats the shared Notion
Applications database as the durable primary record. The Vercel UI also
exposes a per-account Google Sheet after OAuth, but merely having that grant
must not silently change where Victor's actions go. The owner surface now
states **Notion is your default tracker** and keeps Google Sheets behind an
expanded Tracker options control. Victor may enable the Sheet as an explicit
personal mirror; non-owner accounts continue to use their own private Google
tracker. This preserves the existing Notion history while keeping the Google
integration available without forcing it.

## 93. Bound expensive PM direct backfill after production timing check (2026-08-08)

The first full production crawl with every PM synonym sent to every active
Workday/Phenom company exceeded the 25-minute GitHub Actions job budget and was
cancelled before publishing generated state. The dedicated PM GitHub boards and
bespoke big-company endpoints remain broad, while the extra Workday/Phenom PM
synonyms now run only for the first 200 PM-prioritized companies by default,
controlled by `RADAR_PM_BACKFILL_COMPANIES`. The normal direct query list still
runs across the active registry, and PM-source ATS links continue to move the
most relevant companies to the front of both probe and polling order.

This is an operational bound, not a ranking change: PM weight remains `0`, PM
rows remain dashboard-only with `alert_ok=false`, and no PM row enters email,
alert-issue, batch, or RSS delivery.

## 94. Require explicit PM-family wording for abbreviation matches (2026-08-08)

The first production PM harvest exposed a small precision bug: matching the
standalone abbreviation `PM` also classified maintenance and shift titles such
as “PM Technician” and “PM Shift” as product/project-management roles. The PM
matcher now accepts `APM` plus the explicit Product Manager, Product Owner,
Product Management, Project Manager, analyst, researcher, and architect forms
requested for this lane. This removes false PM labeling without changing the
weight or notification behavior of genuine PM-family postings.

## 95. Explain score sections in the drawer without changing ranking (2026-08-08)

The job drawer now gives each stored score dimension a compact plain-English
summary: what the section measures, its point contribution, and why the role
received that contribution (including missing evidence when a section is low).
The exact `score_reasons` strings remain available as the audit ledger, and
final overrides or diversity adjustments are called out separately. This is a
presentation change only: scoring weights, PM behavior, Google's configured
technical new-grad `100`, and delivery rules are unchanged.

## 96. Use a reversible two-click Jobs row selection (2026-08-08)

The Jobs list now treats a row click as a small selection cycle: the first
click uses the existing save-to-To-apply path and colors the row green; the next
click records a local `web_state.excluded` marker and colors the row red while
hiding it from the normal active list. A **show excluded** control restores the
row, and clicking it again clears the marker. Exclusion is intentionally a
view preference rather than a score, crawler, tracker-history, or notification
mutation, so an accidental second click is recoverable and auditable.

## 97. Render the radar progressively with an owner-only load diagnostic (2026-08-08)

The platform previously waited for one `Promise.all` containing Jobs plus every
optional state file before rendering anything. A malformed, slow, or missing
optional file could therefore look like a total site failure. The boot sequence
now renders the shell, loads the critical Jobs board, and then hydrates tracker,
research, culture, company, and other panels independently; each failure falls
back to an empty/default panel while the remaining site stays usable. The
signed-in `VictorJimenez3` owner sees a compact red in-app diagnostic with the
failed paths and retry action. This is intentionally a frontend developer
notice only: it never emails, creates an issue, or exposes failure details to
other accounts, and it does not change score or delivery behavior.

## 101. Make the positive role sample influence Radar ranking (2026-08-08)

The saved/applied sample was previously exposed mainly through a preference
tab and tiny exact-company/title boosts. With 253 selected roles, that left the
actual Radar ordering largely unchanged and made the useful sample feel
disconnected from ranking. The scorer now rebuilds a deterministic preference
profile from `applied.json` on every crawl/rescore: confirmed later-stage roles
weigh more than a save, while closed records contribute nothing.

The profile adds a capped `personal_signal` lift for the observed role-family
mix, recognized sector mix, repeated employers, and recurring meaningful title
language. It only refines the four target technical families, never promotes
off-field or PM rows, never bypasses gates or configured overrides, and appends
reason strings such as `learned role preference` and `learned company
preference` to the existing ledger. Explicit feedback is stored separately so
the old per-save maps cannot double-count the sample or survive an untracked
role. The UI preference page now explains that it is showing the same Radar
signals rather than pretending similarity alone changes ranking.

## 102. Keep AI preference explicit, measure company pace, and expose score controls (2026-08-08)

The positive role sample must not confuse market availability with owner
preference: generic SWE postings are more numerous, but AI/ML remains the
strongest configured technical lane and the sample can add positive signals
without penalizing an underrepresented lane. Eligibility remains the hard
priority over company prestige.

Company pace is not allowed to follow a candidate-supplied label such as
“Johnson & Johnson is fast,” nor a shallow startup-versus-enterprise prior.
Company research prompt v3 therefore excludes candidate priorities, size,
prestige, and generic adjectives from pace classification. It requires a
cited 1–5 pace measure plus at least two observable operating indicators such
as release cadence, on-call/incident load, launch cycles, planning horizon, or
explicit operating rhythm. Missing or weak evidence stays `Not confirmed` and
does not affect ranking; legacy free-form pace claims remain displayable but
are no longer score inputs.

The owner can turn optional score sections on or off from Settings. Baseline
and early-career eligibility remain locked on so the score keeps its meaning;
role fit, sector/mission, company quality, compensation, personal signals, and
timing/access are configurable in `state/score_preferences.json`. A saved
control change triggers a deterministic full rescore, preserves the raw
dimension audit, and records disabled contributions in `score_reasons`.

## 103. Spread score headroom and distinguish duplicate role variants (2026-08-08)

The prior calibration compressed many high-utility roles into the mid/high 90s,
while a level-II title could still inherit the full verified-new-grad utility
before its alert gate demoted it. Rules v13 widens the stable 0–100 mapping so
the 60s through 90s carry useful distinctions, reserves 100 for configured or
exceptional matches, and applies a profile-driven `-28` locked eligibility
contribution to level-II/L4/mid-level titles. They remain visible for research,
but cannot present as true new-grad targets or alert candidates.

Company diversity now distinguishes exact and near duplicates. Same-company,
same-title postings are retained as location/requisition choices and tie with
the strongest displayed variant, including Google-style multi-location rows.
Non-identical titles are compared only inside the same company and role bucket;
when a conservative title-overlap check finds a stronger sibling, the weaker
posting receives a bounded `-1` to `-3` adjustment in addition to the existing
small crowded-company guard. Both adjustments are reason strings, so the owner
can see why two NVIDIA variants are close but not artificially tied.

## 104. Technical internships are a separate, graduation-aware platform lane (2026-08-08)

Victor asked for internship support that friends can use without turning the
new-grad product into a mixed board or an internship email stream. The main
platform therefore has an explicit **New-grad / Internships** switch. The
internship lane has its own profile, curated public GitHub sources, ATS search
terms, score/gate module, workflow cadence, state namespace (`intern_*`),
dashboard directory, GitHub labels, master board, and checkbox reconcile. The
new-grad crawl remains the priority compute path; the internship crawl is
lower-budget, deterministic, and does not require the optional AI pass.

Internship eligibility is evidence-first and auditable. A posting can state an
exact graduation window or class years; otherwise the lane derives likely
freshman/sophomore/junior/senior fit from its start term and the viewer's
expected graduation month. Missing evidence stays visible as open/unknown and
never becomes an unexplained rejection. The expected graduation preference is
viewer-specific and lives in the private Google Preferences tab (with a local
fallback), never in shared crawler state.

Google tracker workbooks now have separate `Applications`, `Internships`, and
`Preferences` tabs, and the selected lane reads/writes only its own tab. The
platform keeps OAuth least-privilege: it requests Drive file access, not Gmail.
Internship GitHub email batches are off by default and can be enabled by the
owner in Settings; new-grad batches have a separate toggle and default on.
This setting controls outbound GitHub notification surfaces, not inbox
reading or application-email detection.

## 105. Keep the memorable Vercel alias signed in with the OAuth host (2026-08-08)

The memorable `job-radar-newgrad.vercel.app` alias originally redirected OAuth
to the older Vercel host, but each host has its own secure cookie. A browser
already signed in on the older URL therefore saw a raw “Already signed in” 409
when it clicked GitHub from the shortcut, while the shortcut itself remained
anonymous.

The original host remains the single GitHub/Google callback host so existing
OAuth registrations and bookmarks do not change. It now returns the browser to
the initiating alias and exposes only a 60-second, AES-GCM-sealed handoff
ticket to an allowlisted sibling host. The sibling exchanges that opaque ticket
for its own httpOnly/Secure session cookie; provider tokens never enter the
frontend, URL, or localStorage. The frontend also attempts the same handoff on
boot so an existing old-host session becomes available when someone simply
opens the shortcut. Signing out clears the callback host and the shortcut.

## 106. Make the alias handoff independent of browser cross-site cookie policy (2026-08-08)

The first alias-sync implementation used a credentialed fetch from the
memorable Vercel URL to the callback host. That is valid server logic, but
browser cookie policy can withhold the callback host's `SameSite=Lax` cookie
from that cross-origin request. In production the symptom was a loop of
`/api/login` → `/api/me` → `/api/session-handoff` with no OAuth callback and no
authenticated alias session.

The callback host now seals the freshly established session into a 60-second
fragment ticket when it returns to an alias. The existing-session path uses the
same ticket, so GitHub and Google both follow one transport. The alias removes
the fragment with `history.replaceState` before exchanging it, and the ticket
contains only the encrypted session payload—not a provider token in plaintext.
The credentialed GET remains as a best-effort convenience for a plain visit to
the alias, but login completion no longer depends on it.

## 107. Internship ranking is neutral and opportunity-focused (2026-08-08)

The internship lane is for friends with different career preferences, so it
must not reuse Victor's new-grad personalization. Internship technical role
families therefore receive the same starting role contribution; sector,
remote status, curated-source provenance, saved/applied history, feedback,
and `personal_signal` are not ranking inputs. The separate deterministic rubric
prioritizes generally useful opportunity evidence: published compensation on a
common annualized scale, a broad recognition tier or bounded cited employer
signal, mentorship/structured learning, hands-on ownership, technical depth,
production or user impact, return-offer evidence, student/graduation evidence,
and freshness.

The rubric is intentionally auditable and conservative. Unknown employers,
missing pay, and missing work-quality evidence receive zero for that dimension,
not a penalty; employer and work evidence are capped so one noisy signal cannot
dominate compensation or eligibility. `radar.internship.RULES_VERSION` is now
2, the persisted `work_quality` evidence survives description-free rescoring,
and the internship workflow rebuilds every stored score and runs `score-health`
before publishing its separate snapshot. New-grad scoring and its priority
compute path are unchanged.

## 108. Internship scores use the full opportunity scale (2026-08-08)

The first neutral internship rubric was directionally correct but compressed
the live board into a 27–68 band: even a Google internship with top published
pay and a tier-one employer signal displayed as 67 because the additive weights
were too small and missing work/freshness evidence left too little headroom.

Internship rules v3 keep the same preference isolation and evidence discipline,
but use a genuine 0–100 display scale. The rubric gives larger, explicit
contributions to flat technical-role access, student evidence, employer signal,
annualized compensation, work quality, and freshness. A strong Google-like
posting with high pay and recognized employer evidence can reach the 80s;
exceptional pay, eligibility, employer, work, and freshness evidence can reach
100. Unknown or missing evidence still contributes zero, never an invented
bonus, and raw utility plus a visible cap reason remain in the audit ledger.
New-grad scoring is unchanged.

## 109. Internship prestige is an explicit general-opportunity dimension (2026-08-08)

The v3 scale made employer recognition visible, but it still conflated two
different signals: broad technical prestige and cited company research. The
internship lane now stores them separately. A friend-facing prestige tier
captures general employer "crackedness" for major technology companies and AI
labs; tier-one employers such as Google, NVIDIA, Microsoft, OpenAI, and
Anthropic receive a deliberately top-end contribution. Cited employer/work
evidence remains a smaller, independent dimension and unknown employers are
never penalized.

This makes a well-paid, student-eligible Google internship score above 90
without importing Victor's saved company preferences, while still allowing
posting-specific work, pay, eligibility, and freshness evidence to separate
roles at the same employer. `radar.internship.RULES_VERSION` is now 4 and the
workflow rebuilds every stored internship score before publishing.

## 110. Keep full-time outliers reviewable without alerting them (2026-08-08)

The internship source set includes broad ATS boards, so some records have no
internship keyword even though they came from an internship search. The lane
must favor false positives over false negatives: ambiguous roles stay in the
snapshot and remain inspectable. A stronger signal is explicit full-time or
permanent wording with no internship, student, class-year, graduation, or term
evidence. Those records now carry `employment_signal: full_time_only`, remain
stored, receive a visible review-only badge, cannot alert, and have their
display score capped below the normal internship threshold. A phrase such as
"full-time offer" inside a real internship is not demoted because positive
internship/student evidence wins. Rules v5 rebuilds the stored snapshot so the
classification is auditable rather than silently deleting possible leads.

## 111. Provide a deterministic internship rescore-only recovery path (2026-08-08)

The internship workflow normally crawls public ATS and aggregator sources
before rescoring. Those external requests can stall independently of the
deterministic scorer, which should not block a rules migration. Manual
dispatch now accepts `rescore_only`; it rebuilds stored internship records,
publishes the generated snapshot, runs score-health, and delivers the normal
surfaces without performing source fetches. Scheduled runs retain the full
crawl path.

## 112. Clean the default internship board with positive posting evidence (2026-08-08)

The internship source set is intentionally recall-heavy, but source provenance
alone was allowing ordinary ATS roles such as senior engineers and managers to
surface in the main list. Rules v6 classifies each posting using auditable
signals: an internship/co-op or seasonal title, positive student/internship
language in the posting body, source-only provenance, unknown evidence, or an
experienced title (including `Sr.`/senior). Only title/body evidence is alert
eligible and shown by default. Source-only, unknown, full-time-only, and
experienced-title records remain stored for false-negative safety and can be
audited with the review-only filter; experienced titles are never alertable.

## 113. Posting lifecycle keeps stale data useful without keeping it active (2026-08-09)

Postings now have a shared deterministic lifecycle across both radar lanes. Definitive
dead-page evidence is classified as `expired` or `filled`; a conservative source-gap
timeout can mark a posting `expired`, while transient fetch failures cannot. Terminal
postings remain in `state/jobs*.json` for two years by default, including bounded lifecycle
events and reason strings, but are excluded from active dashboards, boards, feeds, alerts,
and new tracker actions. The platform History tab exposes that retained data for future
posting-timeline analysis.

Owner-tracked postings are soft-archived from the owner Notion database. Other users keep
their private Google tracker rows, which receive the public lifecycle status and an in-app
notice; application Stage remains a separate user-controlled field. The `lifecycle` CLI
command provides a manual reconciliation/backfill path, and `RADAR_HISTORY_DAYS` plus the
lifecycle age/grace variables control retention and source-gap sensitivity.

## 114. Bridge Victor's production job choice to the private local Resume Studio (2026-08-11)

The production product now treats tailoring as the third owner workflow stage:
find, save, tailor, then apply. Only the authenticated `VictorJimenez3` owner UI
renders Resume Studio controls. Choosing Tailor opens the local loopback service
and saves an unsaved role to **To apply** in parallel, so tailoring is attached
to the same tracked job rather than becoming a separate lab workflow.

The hosted app sends a bounded snapshot of public job metadata plus any job
description Victor pasted into the browser. It encodes that snapshot in the URL
fragment of `http://127.0.0.1:4317/`; fragments are not sent to the hosted
server. The local UI validates and posts the snapshot to the loopback service,
which uses it only when its generated local job state lacks that ID and stores
it only with the private ignored run. CV evidence, prompts, drafts, and PDFs
remain under `CV/.resume_studio/` and never enter production or GitHub.

A user-level launchd service may keep the Studio available at login. It binds
only to `127.0.0.1`, uses the repository virtual environment, and logs under
the ignored private Studio directory. This is intentionally Victor-first;
multi-user CV storage and hosted resume generation remain deferred. Automated
application submission and recruiter messaging are separate future stages and
must retain explicit owner review.

## 115. Keep optional Google tracker failures out of the radar boot path (2026-08-11)

The owner’s production workflow uses Notion as its default tracker; Google
Sheets is an optional personal mirror. A revoked OAuth grant, stale workbook,
or temporary Sheets response therefore must not make the Jobs/Pipeline shell
look broken. `/api/tracker` now classifies provider/read failures during GET
hydration, logs the short error for operations, and returns a disconnected
tracker state so the frontend can continue normally and offer reauthorization.
Writes and unexpected implementation failures remain errors, preserving useful
signals instead of silently hiding real defects.

## 116. Make tracker hydration read-only (2026-08-11)

`/api/tracker` GET is a dashboard readback path, not a migration job. It no
longer formats the workbook or repairs headers/tabs during hydration. That
avoids a permission error on an older but readable personal workbook; explicit
writes and fresh Google connections retain the repair path, so the app does not
trade away tracker correctness when Victor actually asks it to change data.

## 117. Location navigation is a UI TODO over the existing scraper contract (2026-08-12)

The next location feature should let a user select **United States** and expand
it into individual states. Locations outside the United States should remain
selectable at country level without requiring state/province specificity. This
is intentionally a frontend/filtering concern: the current scraper and its
source queries stay unchanged, and the feature must normalize the existing
location values without creating a second ingestion path. Multi-location jobs
must remain visible under every applicable country/state bucket rather than
being assigned to only one location.
## 119. The friendly Vercel alias is the only production door (2026-08-12)

Users are directed to `job-radar-newgrad.vercel.app`, not deployment-specific
Vercel hostnames. Production deployment is therefore a two-part operation:
build the current `webapp/` commit and explicitly alias that deployment to the
friendly URL. The production workflow verifies the live marker and fails when
the alias cannot be assigned, preventing a successful-looking deploy from
leaving users on an older build.

## 120. Resume Studio must re-pack after line optimization (2026-08-12)

Resume Studio now performs a final deterministic, compiled density pass after
provider line edits and again after any critique revision. Shortening a tight
line can expose capacity that the earlier portfolio pass could not see; the
system must re-measure that page, try unused claim-authorized evidence, and
keep only additions that remain one-page and horizontally safe. It repeats
until the next standard bullet overflows or no unused verified candidate can
earn the space. Rejected trials and accepted additions remain in the private
run audit, while core chronological experience and the immutable template are
unchanged.

## 124. Resume Studio uses the Job Radar shell with a private cloud artifact bank (2026-08-15)

The cloud Resume Studio is part of the main Job Radar page rather than a
separate visual product. Its controls intentionally match the local Studio's
four mode contract: Used bullets, AI tailor, Take-the-wheel (moderate), and
Unchained generation. Jobs rows, role drawers, and direct Studio navigation
therefore lead to one workflow and one set of labels; localhost uses the same
UI contract against direct loopback APIs, while production uses the
allowlisted bridge for the private engine.

The source CV, evidence graph, provider sessions, prompts, and generation
execution remain local-only. Victor may explicitly sync the complete local
Resume Bank—including legacy, failed, interrupted, and in-progress entries—
to an app-created `Job Radar Resume Bank` folder in his Google Drive. The
owner-authenticated cloud API stores an index and private copies of generated
PDFs, previews, reports, and posting snapshots, then serves them through a
no-store session proxy. This gives the cloud UI an offline Mac read path
without making source evidence or generated artifacts public. New matching,
generation, and Workshop edits still require the local engine. Existing
production behavior is recoverable through the `resume-studio-pre-bank-redesign-2026-08-15`
rollback tag.

## 125. Tracker and email state must converge without issue timing (2026-08-15)

The application tracker is now reconciled independently of GitHub issue events:
the scheduled tracker-sync job reads external Stage edits and pushes local
changes every 15 minutes. A canonical HTTP posting URL is the identity boundary
for tracker and crawler deduplication; the radar ID still distinguishes role
variants when URLs differ. Existing exact-URL duplicates are merged
conservatively, owner notes and durable references are migrated, and extra
Notion pages are soft-archived into recoverable trash with an audit marker.

Email lifecycle detection is opt-in through the owner inbox secrets. It uses a
bounded 21-day lookback, decoded headers, employer-plus-title matching, and
forward-only stage transitions for confirmations, assessments, interviews,
rejections, and silent-application closure. Ambiguous messages go to a bounded
review queue rather than silently changing a role. Workflow recovery reruns
failed jobs once; a second failure opens or updates one repair issue with the
exact run URL and a copyable Codex repair instruction. No path submits an
application or sends recruiter messages automatically.

## 126. Aggregator links need a verified direct-link fallback (2026-08-15)

Jobright and similar discovery pages are not reliable application targets, but
discarding them would lose breadth. The crawler therefore follows a bounded,
cached batch of aggregator URLs and promotes a direct ATS/employer URL only
when the page, public detail response, or an unambiguous existing direct ATS
record proves the relationship. The original aggregator URL is retained in
`alternate_urls`, source boards are retained in `source_url_variants`, and
alerts/dashboard rows list the available provenance. Cross-source merging is
limited to exact employer/title matches with a compatible location; ambiguous
same-title roles remain separate. `resolve-links` is an explicit bounded
backfill command for existing state, and failed resolution always leaves the
aggregator link usable.

## 127. Resume variants group by job; posting gaps feed a durable private evidence loop (2026-08-15)

Resume Bank identity is the canonical posting URL when available, then the
radar job ID, then normalized company and title. One card represents that job
and expands into every local/cloud version, preventing mode experiments from
looking like duplicate applications. The owner-defined current quality era
starts at the first Google run after the 2026-08-08 Studio overhaul; it is the
default display and sync scope, while all historical entries remain available.

Unsupported exact terms discovered during full-posting matching create one
private question per normalized capability. Questions accumulate posting
provenance across jobs. A concrete owner answer that records where/when and
what happened becomes a high-authority `Victor Q&A` evidence node; an explicit
not-used answer suppresses repetition but never authorizes a claim. Context
inventory and Q&A are available through the allowlisted loopback bridge so the
cloud UI can explain what is known, unknown, and sourced. The underlying
answers and source graph stay in ignored local storage and are not copied by
Google Drive artifact sync.

## 128. Objective resume ranking is a per-posting owner decision aid (2026-08-16)

Resume Studio now ranks finished variants only within their grouped canonical
posting card. The `objective-resume-v1` score is a transparent weighted aid from
deterministic Resume Match, factual/evidence safety, layout safety, and
portfolio diagnostics. Failed or interrupted runs cannot win. Missing
independent provider critique is shown as a confidence limitation rather than
being silently scored as a failed resume, and the feature remains owner-only
with no effect on Radar ranking, application tracking, or submission behavior.

## 129. ATS review is three-state, and contextual hints never authorize claims (2026-08-16)

Resume Studio exposes tailoring performance as evidence-aware diagnostics, not
as a fictional universal ATS score. Each posting term is visibly separated
into rendered and supported, supported elsewhere but omitted, or unsupported.
When the report includes PDF geometry, the cloud bank places a review-only
overlay on the clean preview and names the matching line; it never alters the
application PDF. This follows the useful review pattern in current tailoring
tools while preserving the system's stronger factual boundary.

For unsupported terms, neighboring authorized evidence may suggest a role,
project, course, or repository and generate a specific question about personal
work. Owner-added URLs and places use the same path. These hints are
investigative metadata with `claim_allowed: false`; repository content or a
related existing bullet cannot prove Victor's contribution. Only his concrete
affirmative answer with where/when, action, and outcome creates reusable
claim-authorizing evidence. A place-specific negative suppresses that candidate
without converting the entire capability into a known absence.

## 130. Postgres is an additive system of record with a verified JSON fallback (2026-08-16)

The next persistence layer uses one normalized SQLAlchemy/Alembic schema for
profiles, companies, exact source boards and runs, postings and aliases,
sightings and lifecycle events, score snapshots, applications/events,
preferences/feedback, research and model telemetry, auth, and durable work.
Public IDs remain stable across migration and aliases preserve source identity.
The importer is idempotent and must prove count/hash parity before cutover.

This is an additive migration, not a flag-day rewrite. The deterministic
crawler still starts and publishes its repository JSON state with no database,
AI provider, or web server. Public v1 reads can serve that snapshot until
Postgres is configured. Private APIs stay on the proven legacy owner session
until Better Auth identity is migrated and verified. This preserves the
repo-as-datastore operating model as a rollback path while allowing cursor
queries, event history, transactions, and multiple users where they add value.

## 131. Evidence, eligibility, and personal priority are different signals (2026-08-16)

A single personalized score cannot cleanly answer three questions: what the
posting proves, whether deterministic gates allow it, and how urgently Victor
should act. Posting records therefore publish an objective evidence score, an
eligibility result, and a personal priority tier separately. The old score is
retained during migration and remains the backward-compatible personalized
ordering. Every adjustment and demotion still carries reason strings.

Lifecycle evidence also becomes source-specific. Each posting retains its
exact aggregator or ATS tenant identity, and unseen-source expiry is allowed
only after that same board succeeded. A healthy Greenhouse tenant can no
longer make another employer's absent posting look safely expired. Explicit
dead/filled pages remain authoritative.

## 132. vNext composes maintained standards behind existing safety boundaries (2026-08-16)

The foundation deliberately adopts established components where they already
solve the generic problem: uv for reproducible Python environments,
SQLAlchemy/Alembic for schema and migration ownership, Better Auth for staged
OAuth sessions, LiteLLM as an optional provider adapter, Gmail's read-only
History API for incremental inbox processing, and React with TanStack Query,
TanStack Virtual, and Zod for the cursor client. These libraries do not own
product policy: Radar retains its deterministic gates, call/request budgets,
sequential provider fallback, reason ledger, owner authorization, and graceful
no-secret behavior.

The security boundary is fail-closed. Mutations require the exact trusted
origin, JSON content type, fetch metadata, and a valid owner session; external
HTTP accepts credential-free HTTP(S), resolves and rejects non-global targets,
revalidates every redirect, and applies bounded retries. The local Resume
bridge additionally binds messages to an exact origin, source window, and
cryptographic nonce. Pages is read-only and never stores a repository token in
the browser.

## 133. Toolchain consolidation must preserve branch-local bootstraps (2026-08-16)

Default-branch workflows share an immutable-action, frozen-uv setup and CI runs
Python plus frontend contracts. Jobs that deliberately check out the
independent ChemE branch cannot invoke a local action or lockfile that exists
only on the default branch, so they retain a pinned Python and
`requirements.txt` bootstrap until that branch independently adopts uv. This
avoids centralizing setup at the cost of breaking scheduled cross-branch work.

## 134. vNext API routing fits the current Vercel budget without weakening boundaries (2026-08-16)

Vercel's current project limit is twelve serverless functions. The vNext
endpoints therefore keep their individual modules as underscore-prefixed
implementation files and expose one router function behind an explicit
`/api/v1/:path*` rewrite. The router restores the public URL before delegating,
so Better Auth still sees `/api/v1/auth/*`, while public Jobs keeps the JSON
fallback and owner checks remain in the private handlers. This avoids a paid
plan dependency and preserves endpoint behavior; the prebuild asserts twelve
functions and four static files.

The deployment workflow waits for the Vercel deployment to reach Ready before
aliasing it. The vNext entry itself receives the same strict CSP as its asset
descendants, and live probes verify that auth configuration and source files
are not statically exposed.

## 135. Resume tailoring spends Luna depth where judgment matters (2026-08-17)

Resume tailoring is a staged editorial workflow, but every stage does not need
the same reasoning budget. A controlled comparison on one captured Merck
posting measured Luna low/medium/high at 69/82/76 seconds for the same valid
source-addressed planning task. High produced the safest compiled geometry;
low and medium remained valid but left more near-wraps. Luna max produced no
structured response within 4 minutes 51 seconds and is therefore retained only
as an explicit experiment setting.

The production profile keeps high for the main portfolio writer and
critique-driven revisions, medium for requirement mapping and review/workshop
calls, and low for measured-space selection and one-line geometry repair. The
line editor runs once before deterministic compaction; a second frontier pass
was redundant latency. This preserves the evidence graph, source IDs,
factuality gates, independent-review boundary, and compiled PDF checks while
reducing avoidable latency. The global
`RESUME_STUDIO_CODEX_EFFORT` variable and task-specific effort variables remain
available for reproducible experiments. Max is capped at five minutes per
provider call so a stalled deep-reasoning experiment cannot monopolize a full
run, and each provider-flow record exposes the selected effort for auditability.

## 136. Keep all future tailoring calls on Luna high (2026-08-18)

Victor prefers the quality of the high Luna lane for future tailoring. All
tailoring stages therefore default to and accept only `high`; low, medium, and
max overrides fall back to high. The prior low/medium/max benchmark remains
historical evidence, not an active production profile. The staged evidence,
compiled-layout, and owner-review gates remain unchanged.

## 137. Make the default action queue fresh and preserve posting verdicts (2026-08-19)

The new-grad Jobs view now opens on entry-compatible or unclear experience and
the last month of postings. This is an application queue, not a claim that
older or experienced roles are irrelevant: tracked and Maybe rows bypass those
defaults, and explicit filters still expose the broader research board.
Expired and filled postings remain recoverable in History.

Full rescoring resets only the prior company-concentration adjustment before
rebuilding the score. It must not erase a row-specific quality, experience, or
lifecycle demotion and then restore the row to a sibling's calibrated score.
Exact same-company/title variants can still share utility when no posting-level
verdict separates them; every adjustment remains in the reason ledger.

Jobright's visible “This job has closed.” page banner is definitive liveness
evidence even when the HTTP response is 200 and public detail metadata lacks a
direct application URL. The bounded resolver records a versioned page signal,
marks the row expired before identity matching/touch, and rechecks legacy
`checked_no_direct` caches once. The broader duplicate/alternate-link model
remains conservative and unchanged.

## 138. Batch tailoring starts from today's Pipeline additions (2026-08-19)

Resume Studio adds an owner-only **Tailor today** action that selects up to 12
roles added to the Pipeline during the local calendar day. It reuses the
existing private bridge, tailoring modes, durable run records, concurrency cap,
and review gates. Queueing a batch creates drafts only; it never changes a
stage to Applied and never submits an application. Notion tailored sections and
broader duplicate reconciliation are deferred until the current workflow proves
the batch loop useful.

## 139. Closed-page cleanup must be independent of full discovery (2026-08-19)

The full radar crawl can legitimately spend its 25-minute budget on source
discovery and safe state reconciliation. That budget must not also determine
whether an already-known Jobright posting is removed from the action queue.
`resolve-links` therefore checks only still-open aggregator rows in bounded
parallel batches, mutating state sequentially after network work completes.
The CLI default batch is 200 rows; the scheduled `radar.yml` workflow uses an
800-row production batch in a separate pre-crawl job with a push-race retry.
Definitive Jobright closed-page signals can now advance into History even when
discovery times out; tracking-query variants retry their canonical page path,
and explicit `jobResult.isDeleted` metadata is treated as the same closed
verdict. Transient errors remain auditable, and no expiry is inferred from a
failed request.

## 140. Posting verdicts must lower the live score and snapshots must fit the blob cap (2026-08-19)

Deterministic posting analysis is part of the score users act on, not only an
alert gate. When a newly fetched description establishes a positive experience
floor, the in-memory Job receives the same auditable score penalty as the
stored-record repair path; this prevents a high score from surviving until a
later cycle. Full rescore remains the authoritative migration for older rows.

The committed JSON state is now emitted compactly. It remains ordinary,
sorted, UTF-8 JSON for the browser and Mac companion, but the jobs snapshot
stays below GitHub's 100 MB blob limit during a full score rebuild. This is a
serialization-only change; no records or fields are dropped.

## 141. Canonical posting families prevent location/provider duplicate targets (2026-08-19)

Canonical URL equality remains the strongest duplicate boundary, but it is not
enough for providers such as Jobright that mint a different detail URL for each
location of one employer requisition. Durable repair now assigns a
`posting_family_id` and merges only high-confidence variants: the same
employer, the same work-oriented title core, a hiring-program marker when
titles differ, and compatible location evidence when an official/aggregator
pair exists. When no official anchor exists, same-board aggregator rows also
need a marked early-career/program title and the same posting calendar day.

The surviving record retains all locations, alternate URLs, source variants,
and `posting_identity.matched_by` reasons. Applied, shortlist, alert-history,
web-state, and existing Notion references follow the alias to the survivor;
duplicate Notion pages are soft-archived, never destroyed. Ambiguous direct
same-title requisitions remain separate even when their locations match. The
repair runs both on the durable pre-crawl state and on each fresh discovery
batch, so a new official row cannot generate a duplicate alert while waiting
for the next scheduled repair.

Resume Studio's owner-only **Tailor today** flow now has an explicit
`to_tailor` application stage between `saved` (**To apply**) and `applied`.
Successful batch queueing moves the role into that lane but never claims that
an application was submitted. The stage is carried through the classic UI,
Notion mapping, email forward-only ordering, legacy/modern Google tracker
adapters, and the staged applications API. Notion status options remain a
manual setup step because Notion's API cannot create them.

## 142. Resume Studio stays a ready loopback companion (2026-08-20)

The private Resume Studio execution engine remains deployed as a per-user Mac
launch agent rather than a Vercel function. It requires the local CV corpus,
provider CLI sessions, filesystem-locked canonical resumes, and durable local
PDF/report tools; moving those inputs to hosted infrastructure would be a
material privacy and persistence change, not a routine deployment. The Vercel
application remains the owner/session-gated control plane and safe fallback.

The launch-agent installer retries transient `launchctl` bootstrap races and
waits for `/api/health` before reporting success. The engine also trusts the
crawler's current persisted score projection on cold start and only performs
the full compatibility rebuild when records are stale. This preserves the
auditable stale-record path while keeping the local UI responsive with the
current 45k-record snapshot.

## 143. Resume Studio uses a private cloud queue with a local execution worker (2026-08-20)

The owner-only Vercel workspace now has a durable Resume Studio queue in the
same private Google Drive boundary as the Resume Bank. It stores only a
sanitized public posting snapshot, tailoring mode, queue state, and local run
reference. When the Mac companion is awake, the production page dispatches at
most two queued items through the existing allowlisted loopback bridge and
mirrors terminal status back to Drive. When the Mac is asleep, single and
batch tailoring can still be saved, and the items remain visibly queued.

This is intentionally a two-layer deployment rather than putting the CV,
provider sessions, evidence graph, LaTeX toolchain, or generated PDFs into a
stateless hosted function. The local engine remains the only execution
authority; the cloud layer provides durable selection, queueing, status, and
the owner-only entry point. A browser tab on the production workspace must be
open for automatic dispatch when the Mac reconnects.

## 144. Resume Studio evaluates tailoring comparatively and hard-gates blockers (2026-08-20)

Resume Studio now emits a deterministic `job_intelligence.json` requirement
snapshot and a `tailoring_audit.json` decision artifact for each new run. The
audit keeps candidate-to-role fit separate from tailoring quality, compares the
tailored text with the locked canonical baseline, and classifies material
changes as supported gains, questionable changes, regressions, missed
opportunities, or blockers. It records evidence-backed posting terms,
unsupported gaps, unused supported evidence, portfolio warnings, and the
posting/run/evidence hashes needed to inspect a result later.

Factuality, eligibility, layout, privacy, and independent-review failures are
readiness gates rather than weighted-away deductions. The owner-facing result
therefore reports `ready`, `review`, or `blocked` plus fit and tailoring
judgments; it does not present a universal 0–100 hiring prediction. Existing
objective Resume Bank ranking remains a transparent same-posting shortlist aid,
not a replacement for this comparative audit or for owner approval.

The full audit and candidate evidence remain on the Mac. The cloud queue and
Resume Bank receive only a sanitized summary and queue/run correlation, so the
new quality-control layer does not change the private execution boundary or
claim that a completed run has improved an external hiring outcome.

## 145. Resume Studio adjudicates explained tradeoffs and repairs material loss (2026-08-20)

The first comparative audit exposed a false-negative failure mode: it counted
every omitted canonical project bullet, every nonblocking portfolio warning,
and every low-priority context term as a regression. Resume Studio now uses the
decision ledger and source/entry labels to recognize an explicit, source-backed
replacement. Only unexplained loss of meaningful evidence remains a missed
opportunity; low-priority omissions remain visible as advisory questions.

The audit v2 artifact adds a bounded recommendation—`tailored`, `base`, or
`review`—and a corresponding `prefer_tailored`, `prefer_base`, or
`needs_review` decision. This is deliberately not a universal score. When a
material deterministic regression remains, one Codex repair pass receives the
findings, produces a complete evidence-grounded replacement plan, and is
accepted only if it beats the prior source-aware comparison key and passes the
one-page render gate. A missing Claude/independent lane still prevents `ready`;
the repair pass cannot manufacture independent confidence.

## 146. Resume Studio uses a Codex Luna multi-role jury (2026-08-21)

Victor no longer has Claude Code available, so the active Resume Studio system
must not discover, call, or describe a Claude provider lane. `provider_commands()`
now exposes only the first-party Codex CLI, and `run_provider()` pins every
stage to `gpt-5.6-luna` while stripping API-key and arbitrary-endpoint
fallbacks. The Mac worker's health contract is correspondingly Codex-only.

The evaluator remains independent from the writer at the responsibility level:
each enhanced run launches four fresh, role-separated Codex critic calls for
evidence integrity, recruiter skim quality, technical conviction, and screening
/eligibility. Their outputs are combined only after structured-response and
role-label validation. This is useful adversarial coverage, but it is a
same-model jury—not vendor-independent evidence—and the UI/report says so.
The new `critic_jury` gate is required for readiness; the old
`independent_review` field remains a readable compatibility alias and is marked
partial for same-model jury runs. Missing or malformed role results leave the
run in review. The initial panel stays on high Luna effort; post-revision
rechecks use bounded medium effort because the lab showed that four concurrent
high-effort rechecks could hit the provider timeout after producing no
structured JSON. This is a latency safeguard, not a readiness bypass: the
recheck's model/effort/status is recorded and an unavailable recheck leaves the
final run in review. No email or external delivery is part of this change.

## 147. Resume Studio seals evaluator inputs and validates the quality lab (2026-08-21)

The previous same-model jury contract was strengthened into a separate
`resume-evaluator-v2-sealed` process. Its frozen rubric is hash-attested; the
writer cannot provide prior critique, writer feedback, readiness, approval, or
score controls. The evaluator receives only a bounded packet containing the
base/candidate renders, target posting, authorized evidence, deterministic
checks, and base-to-candidate comparison. It returns critique-only structured
findings—never a composite score or readiness decision—and the parent accepts a
panel only when every required role is present, correctly attested, and running
in the sealed lane. Repair candidates receive a fresh panel before acceptance.
The evaluator's temporary cwd is outside the writer run directory and is
removed after each call; durable artifacts retain the packet/result hashes and
contract metadata.

The first Stryker lab run measured a real operational boundary: both the
Max-effort revision and audit-repair writer calls consumed their 480-second
budgets without structured replacements, while all four Max evaluator roles
returned valid findings. The active policy therefore keeps Max for initial
authoring and evaluation, but uses an explicit High-effort override for
repeated writer repairs so critique can actually produce a candidate. This is
recorded in provider flow and is subject to another comparative benchmark; it
is not a readiness bypass.

The quality lab separates broad deterministic coverage from expensive frontier
calls. `scripts/resume_studio_benchmark.py` fetches and matches a balanced
posting corpus concurrently, then runs a sector/company-diverse full sample
through the actual Luna Max writer and sealed evaluator. Manifests retain the
control cohort, run outcomes, latency, panel completeness, audit findings, and
failures. This is evidence about pipeline behavior and evaluator reliability,
not a claim that any local score predicts a hiring outcome. No evaluation
result may be edited to force a pass.

## 148. Resume Studio normalizes panel consensus and preserves fit gaps (2026-08-21)

Raw critic responses remain durable and role-specific, but the parent audit no
longer counts every differently worded `blocking_issues` entry as a distinct
blocker. Near-duplicate concerns are collapsed into one audit finding with
supporting roles, support count, agreement, and representative variants. This
prevents a four-role same-model jury from manufacturing a larger loss merely
through paraphrase while retaining the underlying evidence for inspection.

The parent also classifies concerns into hard safety/layout blockers,
tailoring regressions, and candidate-role fit gaps. Unsupported or fabricated
claims, eligibility/privacy conflicts, parser/compile failures, and material
layout failures remain non-averagable gates. Lost evidence and avoidable
redundancy remain comparative tailoring regressions. A missing capability such
as testing that is not present in the authorized evidence bank is recorded as
a fit gap and cannot justify inserting the job's keyword. Candidate fit is
therefore descriptive rather than a hidden readiness gate: a moderate-fit
candidate can still have a high-quality, evidence-safe tailored resume.

The benchmark manifest now checkpoints each completed full run, records
quality rejections separately from execution failures, and exposes the sealed
evaluator contract alongside progress. This makes a long parallel lab
recoverable and prevents a quality rejection from being misreported as a
harness crash.

## 149. Resume Studio uses prior drafts only as explicit pairwise controls (2026-08-21)

Historical company-tailored PDFs remain outputs, not candidate-evidence
authority. When Victor asks to use one as a starting point, the lab may compare
it explicitly as a provisional control while the evidence graph remains sourced
from the canonical/private corpus. A four-role sealed Luna Max control compared
the saved Merck AI PDF with the fresh Stryker candidate and returned
`prefer_base_merck`: factuality and privacy passed, but the candidate had a
consensus near-wrap defect plus lost high-information evidence and repeated
AI/RAG/backend stories. The verdict is qualitative and the Merck run remains
owner-unapproved; it is not a 0–100 hiring prediction.

## 150. Resume Studio gets a final source-preserving geometry recovery (2026-08-21)

The broad Luna Max lab exposed a real last-mile failure: a Junior ERP
tailoring run reached the audit-repair stage but ended with one wrapped bullet
and two near-wraps. Rejecting that artifact was correct, but abandoning the
run without trying the already-authorized source wording left a deterministic
quality repair unused. The worker now performs one bounded final recovery when
the hard one-line gate is still unsafe: restore the exact source text for
unsafe rewritten bullets, try conservative source-preserving compactions, and
compile the result. The exact recovered artifact must pass a fresh complete
sealed four-role panel before acceptance; evaluator criteria, rubric hashes,
and layout thresholds are unchanged. An unsafe or incompletely rechecked
candidate remains rejected and the run records `final_geometry_recovery.json`.

## 151. Resume Studio publishes the comparative winner (2026-08-21)

The lab showed that correctly rejecting a tailored candidate was not enough:
the run could still leave that inferior candidate as the primary PDF while the
audit recommended the canonical base. The worker now applies the audit's
`recommended_version` as an artifact-selection contract. `tailored` keeps the
generated PDF primary; `base` and `blocked` make the immutable canonical PDF
primary and retain the generated artifact as `tailored_candidate.pdf`, with
`base_control.tex` and a `winner_artifact` receipt. This changes no evaluator
rubric, threshold, or evidence authority and never edits the immutable source.

## 152. Resume Studio makes control losses explicit to repair writers (2026-08-21)

The broad lab showed repeated repair behavior: the writer understood critic
prose but did not receive a compact inventory of which canonical bullets and
supported terms had actually been lost. Repair feedback now includes bounded
unexplained canonical losses, lost supported terminology, project swaps, and
portfolio-overlap warnings, with explicit rules to restore or justify those
losses before adding new wording. This remains a writer-input improvement only;
the sealed evaluator packet, rubric hash, and pass thresholds are unchanged.

## 153. Resume Studio bounds compiled measured-space search (2026-08-21)

The quality lab also exposed an avoidable latency cliff in the deterministic
page-capacity helper: every candidate could trigger six single-removal and
fifteen two-removal LaTeX compilations before being rejected. The helper now
examines the top four removal candidates, retaining the direct trial, all four
single swaps, and all six two-bullet swaps. This reduces the compiled frontier
from 22 trials to 11 per candidate while preserving the only swap class that
can replace two weak lines with a stronger two-line entry. It changes no
evaluator rubric, evidence authority, layout threshold, or readiness gate.

## 154. Current Stryker lab validates honest base selection (2026-08-21)

The absolute-path merged-code Stryker run
`CV/.resume_studio/benchmarks/stryker-latest-merged-absolute-20260821/runs/40f4734b66df`
completed in 2,715.9 seconds with strong fit (97), but the tailored artifact
was correctly rejected: `do_not_ship`, `blocked`, five tailoring regressions,
one hard blocker, zero recorded gains, and loss weight 13. Audit repair
improved the comparison preference key from `-17` to `-13`, but did not make
the candidate beat its control. The four-role sealed panel completed in every
round under the fixed contract fingerprint and rubric hash. The worker then
made the immutable canonical resume the primary PDF and retained the rejected
candidate as `tailored_candidate.pdf`; this is a winner-selection result, not
a forced evaluator pass.

The final candidate's losses included authorized REST/API evidence, the
Quantum project and its validation/award evidence, explicit 4+ agent
coordination, and portfolio diversity; its repeated AI/RAG/backend narrative
remained too prominent for the Stryker role. Missing testing, SOLID/design
patterns, traceability, UI, and stakeholder evidence stayed fit gaps rather
than being invented. A fresh four-role qualitative jury comparing this
candidate against the saved Merck healthcare draft completed in 393.7 seconds:
all factuality and privacy checks passed, but the mixed gains (JWT access,
document extraction/caching, HackMIT validation) did not outweigh losses in
REST, safe fallback, explainability, health/security evidence, and distinctive
portfolio coverage. Merck remains a provisional safer control, not an evidence
authority or exact hiring score.

## 155. Resume Studio records audit-repair density prerequisites (2026-08-21)

The next Stryker run exercised the post-repair quality path under the merged
code at
`CV/.resume_studio/benchmarks/stryker-post-repair-density-20260821/runs/78044c21145b`.
It ran 3,557.3 seconds with 26 Codex Luna calls; every sealed evidence,
recruiter, technical, and screening role completed in each recorded round
under the same contract and rubric hashes. The audit-repair writer produced a
candidate that failed the one-page geometry prerequisite, so the new
post-repair density refill correctly did not run. Final geometry recovery
restored three authorized source lines and passed a fresh sealed panel, but
the resulting candidate still had zero comparative gains, loss weight 15,
five regressions, one blocker, and twelve questions. The immutable base was
therefore selected as the primary artifact again.

The implementation now records `post_density.status` explicitly as
`accepted`, `rejected`, `not_needed`, or `not_run` in the audit-repair log.
An accepted repair may consume measured space only through compiled,
source-authorized additions; the exact changed artifact must pass a fresh
complete sealed panel and improve the source-aware comparison, otherwise the
already accepted repair is restored. This improves observability without
changing the evaluator rubric, evidence authority, geometry gate, or
readiness thresholds.

## 156. Resume Studio preserves control evidence and bounds the default authoring lane (2026-08-21)

The failed tailored-win cohort exposed two separate product failures that
must not be solved by weakening the evaluator: the writer/compiler could trade
away high-information canonical proof for repetitive role keywords, and the
audit had no positive finding for an added line unless it happened to change
keyword coverage. The system now supplies a bounded ranked receipt of
quantified, validated, integration, and ownership evidence from the immutable
base resume, gives those lines a bounded packing bonus, and counts an added
line as a gain only when a complete sealed critic panel independently confirms
the new target-relevant strength. Panel comparison status is conservative
(the worst determinate role result wins), while an unavailable role does not
erase determinate comparisons from the other roles. A layout-capacity phrase
is no longer a hard blocker unless it describes an actual layout failure; the
deterministic geometry gate remains hard.

The normal enhanced path is now the `balanced` authoring profile: deterministic
packing first, no model space/line-edit call when the render is already safe,
and one writer-repair round. The prior frontier remains available as
`quality_profile=deep` for difficult or controlled runs. A repair candidate
that fails the deterministic one-page/horizontal prerequisite is rejected with
an explicit receipt before the expensive four-role recheck. These are writer,
compiler, and scheduling changes only; the sealed evaluator process, contract
fingerprint, rubric hash, evidence authority, hard gates, and acceptance
thresholds remain unchanged. The paired fresh-job experiment recorded under
`CV/.resume_studio/benchmarks/quality-timing-experiment-20260821/` is the
validation required before treating the default lane as successful.

## 157. Resume Studio fail-closes incomplete panels and records the timing/quality result (2026-08-21)

The live Stryker experiment separated the timing win from the quality result.
The prior deep path took 3,557.3 seconds and 26 Codex Luna calls while still
selecting the immutable base. The bounded `balanced` path completed a full
four-role panel in 635.5 seconds with 6 calls—about 5.6x faster and 77% fewer
calls—by removing routine space expansion, critic-driven revision, and
audit-repair cascades. It retains one conditional line-geometry editor, the
deterministic compactor, source-addressed control recovery, and the same sealed
Max evaluator.

The candidate still did not earn a win. The complete panel found negative
comparative uplift, with gain weight 8 versus loss weight 19 before the
post-processing correction. The substantive losses were repeated J&J/Multi-
Agent AI/RAG/backend stories, removal of the 400+ scholar presentation, a
duplicated All-NBA validation line, and omission of stronger authorized UI,
REST, dashboard, and documentation evidence. Missing testing, SOLID/design
patterns, Agile/code review, AngularJS, and formal requirements traceability
remain candidate-role gaps, not claims to insert. The generated candidate is
therefore archived as `tailored_candidate.pdf`; the immutable base is primary.

One run also timed out its screening role after 360 seconds while the other
three roles completed. That exposed a selector bug: partial panel findings
could influence a `prefer_tailored` recommendation even though readiness was
correctly false. `final_winner_version` now treats `review` as fail-closed and
keeps the canonical base primary; partial findings remain diagnostic. The
normal panel ceiling is 480 seconds per role to reduce provider-jitter false
failures without restoring the old multi-round cascade.

The same complete panel was replayed after fixing another evaluator parsing
false positive: a sentence explicitly saying unsupported target terms were
“not claims made” was previously counted as an unsupported-claim blocker. The
replay removes that blocker and changes the audit to honest `review`/
`prefer_base`, but the candidate still loses on seven substantive regressions
and one missed opportunity (gain weight 8, loss weight 14 after the correction).
The sealed evaluator contract, rubric hash, and evidence authority were not
weakened. Receipts are under
`CV/.resume_studio/benchmarks/quality-timing-experiment-20260821/`, including
`runs/6706937669e7/post_patch_reanalysis.json`.

## 158. Resume Studio calibrates change attribution and bounds Unchained opportunity search (2026-08-21)

The next fresh Unchained Stryker run completed in 1,596.4 seconds with 12
Codex Luna calls and 188,841 recorded tokens. Every initial and recheck role
in the sealed evidence, recruiter, technical, and screening panels completed,
but the final comparative decision still preferred the immutable base. The
candidate had real UI/REST gains, yet also lost or weakened stronger
source-backed proof and left portfolio gaps; the system correctly did not turn
those mixed findings into a tailored win. This is the current quality result,
not an execution failure.

Three evaluator/harness corrections are now part of the contract around that
result. A source citation with a provider typo is repaired only to the exact
primary graph-authorized bullet, rather than making the whole plan look
unsupported. A candidate with no material base-to-tailored change is labeled
`unchanged` and skips semantic repair, so layout-only churn cannot trigger a
rewriting cascade. Finally, the parent clusters variable same-loss wording by
semantic family and demotes a regression raised by only one non-hard role to a
reviewable `QUESTIONABLE` finding; hard safety, privacy, eligibility, and
unsupported-claim gates remain fail-closed.

The production Unchained profile now uses a high-effort author/planner, a Max
sealed evaluator, and one deterministic opportunity counterfactual before the
panel. That pass may surface exactly one unused, claim-authorized,
source-verbatim line from an already selected entry, paying for it with a
bounded marginal replacement and compiling it before judgment. It cannot add a
heading, invent a term, or approve its own change. The old Unchained
audit-repair/recheck cascade is disabled because the Stryker lab showed it
added roughly twelve minutes without producing a positive comparison; the
deep/search lanes retain repair for controlled quality experiments. No
evaluator rubric, evidence authority, readiness gate, or production artifact
was weakened, and the new path is covered by the repository test suite.

## 159. Unchained produces a positive Stryker pairwise result without hiding tradeoffs (2026-08-22)

The first end-to-end validation of the integrated Unchained path completed at
`CV/.resume_studio/benchmarks/unchained-frontier-validation-20260822/runs/88ff48da72e5`.
It took 909.2 seconds (15m09s) and 7 Codex Luna calls, versus 1,596.4 seconds
and 12 calls for the preceding Stryker run that still selected the base. The
new bounded opportunity pass surfaced the exact authorized REST endpoint line
`project:emotion-aware-ai-transcription-1st-place-ai-anal:b6`, compiled a
one-page artifact with zero near-wraps, and displaced no existing bullet.

All four sealed Max critics completed. Their comparative audit preferred the
tailored candidate with gain weight 7 versus loss weight 4: it confirmed
explainable-AI outputs with confidence labels/reasoning traces/citations,
JWT-verified row-level access, and explicit 11-endpoint REST/API ownership.
The audit still records two regressions and one missed opportunity: the
tailored version loses J&J Pandas/SQL version-conflict evidence, loses the
Multi-Agent 4+ agent-coordination mechanism, and does not explicitly surface
the supported `software engineering` term/UI ownership. Those remain visible
questions rather than being averaged away. No hard blocker was found.

The artifact is therefore `winner_version=tailored` and
`recommended_version=tailored`, but `approval_state=awaiting_review` and
`review_ready=false` remain correct because this is a same-model Luna jury,
not independent-vendor or hiring-outcome validation. The result is a
measurable comparative improvement for this posting, not an 84/100 hiring
prediction or evidence that every role will improve.

## 160. Ordinary tailoring uses one High effort and routes broad roles by primary track (2026-08-22)

The normal Resume Studio and benchmark paths now use one explicit
`gpt-5.6-luna` High effort level for gap analysis, authoring, line editing, and
all four sealed evaluator roles. Max remains available only for the deliberate
`deep` quality frontier or an explicit override. This makes timing and quality
comparisons interpretable and matches Victor's standing preference; provider
flow still records model, effort, latency, status, and observed tokens for
every stage.

Job intelligence is now `job-intelligence-v2`. It produces a deterministic,
auditable role-focus receipt with a primary track, adjacent tracks, confidence,
matched title/body signals, and per-requirement role relevance. The tailor and
sealed evaluator are told to preserve primary-track mechanisms, metrics,
validation, and ownership evidence when an adjacent ATS term competes for the
same page space. This addresses the observed Stryker ambiguity without
pretending that a routing label changes candidate fit or authorizes unsupported
claims. Hard eligibility and evidence gates remain unchanged.

The benchmark now selects recently listed, non-terminal roles by default,
rejects definitive closed-page banners after fetching, and preserves the
fresh-open check plus provider timing/effort metadata in its manifest. This
creates a repeatable test set from the live radar rather than recycling old
experiments.

## 161. Ordinary geometry cleanup is time-bounded after the fresh cohort (2026-08-22)

The fresh-open eight-role High-effort cohort completed 8/8 runs with complete
four-role panels, but receipts showed that the optional line editor and the
post-edit deterministic density search could dominate wall time. The ordinary
balanced/search lanes therefore cap the line-editor fallback at three minutes,
cap post-edit density expansion at two rounds, and test only the top two
removal candidates for a two-bullet swap. The `deep` profile retains the longer
frontier for explicit quality experiments. These are scheduling/search bounds;
they do not weaken evidence authority, the sealed evaluator, the geometry gate,
or the fail-closed base-versus-tailored decision.

## 162. Reject repeated proof anchors and ungrounded Skills additions before judging (2026-08-22)

The post-fix Neuralink/Qualcomm validation confirmed complete High panels but
also exposed two writer-side weaknesses. Same-entry bullets could repeat a
metric/mechanism story without enough textual similarity for the old duplicate
guard, and a Skills rewrite could cite valid evidence while adding an unrelated
technology such as `pytest`. The curator now removes the lower-priority
same-entry proof duplicate using shared anchors, while Skills validation checks
every newly introduced target-vocabulary term against the cited
claim-authorized nodes. These changes reduce known regressions without changing
the evaluator rubric or treating keyword coverage as evidence.

## 163. Re-seal the exact final artifact after late portfolio mutations (2026-08-22)

The fresh-open cohort showed a remaining quality-control loophole: revision,
density, and audit-repair passes can legitimately return a new source-addressed
plan after the original packer's duplicate guard and sealed panel. That allowed
the final PDF to reintroduce same-entry repeated metric/mechanism stories such
as the 2.74% validation or 10,000-sample calibration evidence. The curator now
selects the stronger source line when a same-entry semantic duplicate is found,
and `deterministic_final_portfolio_guard` runs on the exact final plan after all
late mutations. If it changes the plan, the result must compile safely and
receive a fresh complete four-role sealed panel; the prior panel is never reused
for a changed artifact. If the recheck is incomplete, the run fails closed and
the generated artifact remains diagnostic. The guard is source-preserving and
does not add keywords, rewrite claims, or alter evaluator thresholds. Focused
tests cover the reintroduced-duplicate case and the deterministic portfolio
metrics receipt.

## 164. Detect repeated mechanism stories without generic cross-entry false positives (2026-08-22)

The first final-guard cohort found a residual form of duplication: two All-NBA
bullets could repeat `resampling`/`stratified validation` without sharing a
numeric anchor, and a PostureMax project could repeat the experience's
10,000-sample calibration story across entries. Same-entry duplicate detection
now recognizes a narrow, two-term mechanism bundle for validation,
calibration, debugging, and troubleshooting. Cross-entry deletion is stricter:
it requires two distinctive shared terms plus a shared numeric anchor, or the
same mechanism bundle. Generic words such as `workflow`, `systems`, and `AI`
cannot delete a project on their own. The resulting curator replay removed the
two observed regressions while preserving generic fixture breadth; real-role
reruns are required before treating this as a quality improvement.

## 165. Use authoritative source wording as a bounded geometry fallback (2026-08-22)

The mechanism-guard Anduril replay exposed a separate reliability gap: the
High line editor timed out at its three-minute cap, and the deterministic
compactor could not shorten a long Skills row or an expanded posture bullet,
so the hard one-line gate rejected an otherwise source-valid candidate. The
geometry compactor now tries the exact shorter authoritative source wording
when a generated line is unsafe, plus source-preserving abbreviations for
long Skills labels. On the failed Anduril artifact this produced a one-page
PDF with zero wraps and zero near-wraps in an offline compiled check. The
result still requires the normal sealed panel; the fallback cannot invent a
claim or lower the geometry threshold.

## 166. Do not spend microscopic page capacity by trading away evidence (2026-08-22)

The first portfolio-search receipts exposed a writer-side regression that the
duplicate guard could not catch: after authoring, the deterministic density
pass saw only `0.03--0.06pt` of measured capacity and swapped out distinctive
mechanisms such as secure collaboration, market-data calibration, transcript
synchronization, or qubit encoding for unused but less informative lines.
The sealed jury correctly rejected those candidates, but the system had
already spent latency creating a worse artifact.

Ordinary `balanced`, `search`, and `search_single` profiles now disable
deterministic content expansion. They still enforce the hard one-page and
one-line geometry gates, preserve source-aware control recovery, and retain
the complete sealed panel. A content replacement must come from the authored
role thesis or an explicitly tested search candidate, not from microscopic
whitespace. The explicit `deep` profile remains available for controlled
frontier experiments. On the post-fix Uber fresh-open case, the unchanged
High Luna author/panel produced a `prefer_tailored` result in 631.9 seconds
with no blockers; the final plan matched the authored portfolio and no blind
density swap occurred.

## 167. Keep project-level role-floor swaps experimental until they win (2026-08-22)

The role-evidence floor is retained as a tested lab helper because it can
identify an omitted project with a stronger primary-track mechanism than the
author selected. It is not enabled in `balanced`, `search`, or
`search_single`: the Anduril experiment showed that even a plausible React/
systems project can displace more distinctive evidence and remain a negative
comparative result. Independent portfolio variants and the sealed panel are a
better experiment for this hypothesis than silently mutating every authored
candidate. The run receipt now records `disabled_by_quality_profile` so the
absence is explicit rather than mistaken for a missing evaluator stage. A
same-job A/B replay supports that choice: ByteDance with the floor enabled had
loss weight 24 plus an unsupported-claim blocker, while the no-floor High
replay had loss weight 14, no unsupported-claim hard failure, and still
correctly stayed base because of eligibility and genuine portfolio
redundancy.

## 168. Unchained stress test must fail closed on broadened claims (2026-08-22)

The post-fix Unchained Anduril run completed in 601.0 seconds using
`gpt-5.6-luna` High for gap analysis, drafting, line editing, and all four
critic roles. Its opportunity pass found an authorized Python/simulation
line, but the writer also broadened SynapSense into unsupported claims about
asynchronous processing, Python modules, behavioral monitoring, and inferred
emotional responses. The sealed evidence panel reported those claims along
with the unresolved experience and clearance blockers, so the audit selected
the immutable base (`do_not_ship`/`blocked`). This confirms that Unchained is a
creative authoring lane, not an approval shortcut; generated breadth must
still survive exact source scrutiny.

## 169. Enforce source-level provenance for rewritten technical claims (2026-08-22)

The Anduril replay exposed two related quality-control gaps. First, an author
could replace several canonical bullets inside one selected project with
noncanonical lines, leaving a distinct mechanism unprotected while the audit
accepted a vague project-level “reorder” explanation. Source recovery now
restores every omitted canonical line for which a selected noncanonical line is
available to displace, unless the ledger names the exact source tradeoff. When
the replacement and omitted line share a signal family, the redundant addition
is displaced first. The audit likewise requires the exact omitted source ID or
enough of the omitted line to identify it; naming only the parent project is
not an explanation for losing a bullet.
The structured decision ledger now also accepts explicit `source_ids`, so a
provider can record the exact tradeoff without burying an identifier in prose.

Second, the author rewrote a SynapSense dashboard line with C++/asynchronous/
backend claims while citing only the dashboard source bullet. Enhanced-plan
validation now lints a narrow set of high-risk technology and implementation
anchors. An introduced anchor must appear in the primary bullet or in a cited
supporting/claim-authorized source; otherwise the line reverts to its
authoritative wording before the sealed panel. This is provenance lint, not a
semantic truth oracle; public corroborating nodes remain non-authorizing, and
the independent four-role panel remains mandatory.

The post-fix Anduril replay completed in 551.4 seconds with `gpt-5.6-luna`
High at every quality-critical stage and all four critic roles complete. It
selected the canonical project portfolio, produced no added unsupported
bullet, and correctly stayed `base`/`blocked` because of the experience
eligibility blocker and six supported-but-unsurfaced terms. Focused Resume
Studio tests cover both the canonical recovery and uncited-anchor reversion.

## 170. Give generation a compact supported-skills checklist, but keep recall fail-closed (2026-08-22)

Gap analysis can identify supported fundamentals that a writer still omits,
so ordinary generation now receives a compact checklist containing only
direct/adjacent requirements marked `tailor_skills`, their exact terms, and
authorized evidence IDs. The instruction is binding but conservative: surface
the term in a meaningful cited body line or one existing Skills rewrite, and
never add a term whose evidence cannot authorize it. This is a writer recall
aid, not a reason to relax the evaluator or force every posting term into the
resume.

The fresh-open Nucleus Biologics replay was a useful negative result. It
completed in 609.5 seconds with `gpt-5.6-luna` High at every quality-critical
stage and all four critic roles. The draft added defensible REST/access-control
evidence and introduced no unsupported claim, but still omitted authorized
documentation, PostgreSQL, Linux, AWS, and communication signals while
dropping the distinctive Quantum Stock Simulator portfolio. The sealed audit
therefore kept the base and marked the application blocked for the unresolved
experience requirement. The checklist is retained as a measured hypothesis;
future work should improve evidence selection/packing rather than turn it into
a keyword quota.

## 171. Reject planner-denied technologies before supported-term promotion (2026-08-22)

The first checklist replay exposed a normalization edge case: a gap-analysis
reason such as “Docker is supported; Linux/AWS are unsupported” could still
promote the later-mentioned terms because denial matching only recognized
“do not claim AWS”-style wording. The denial detector now recognizes postfix
forms such as “AWS is unsupported” while respecting sentence boundaries, so a
negative mention cannot become a supported generation opportunity.

The corrected Nucleus replay at
`CV/.resume_studio/benchmarks/denial-fix-nucleus-20260822/runs/pending-1787395673`
completed in 570.8 seconds with `gpt-5.6-luna` High and all four critic roles.
Its normalized checklist contained documentation and Docker only; Linux and
AWS were excluded. The comparative audit moved from `tailoring: regressed` to
`tailoring: improved`, with no unsupported rendered claim, but remained
`do_not_ship`/blocked because the eligibility gate and a remaining portfolio
regression still dominated. This is evidence-grounding progress, not proof
that the Nucleus application is ready.

## 172. Require bullet-level ledgers for dropped canonical projects (2026-08-22)

The Stryker replay exposed a remaining accountability hole: the writer
correctly explained replacing Quantum Stock Simulator with a healthcare/security
project, but named only two of the three removed Quantum bullets. The omitted
historical-market data pipeline therefore disappeared behind a valid
project-level rationale. Enhanced-plan validation now rejects a dropped
canonical project unless its decision ledger names every omitted canonical
bullet `source_id`; a project heading or parent entry ID is not enough.

This is a preflight safety gate, not a preservation mandate. A well-supported
project swap can still pass when every displaced source line is explicitly
accounted for, and the sealed panel still judges the resulting artifact. The
old Stryker plan is now rejected by the deterministic preflight with the exact
missing `...:b3` source ID. Focused Resume Studio coverage is 156 tests.

## 173. Reject semantically misplaced gap-analysis terms (2026-08-22)

The Stryker gap map also attached the generic `software engineering` term to
networking-protocol and AngularJS requirements. Normalization now retains a
provider term only when it appears in the requirement, the provider's
explanation, or the cited authorized evidence. The deterministic ATS inventory
still restores independently supported terms, so this removes a bad
requirement-to-term association without hiding legitimate coverage.

Focused Resume Studio coverage is now 158 tests. The old Stryker artifact was
already correctly blocked by the sealed panel; this change prevents its
misplaced checklist associations from reaching a future generation prompt.

## 174. Portfolio search must honor critic hard gates (2026-08-22)

The first three-variant Stryker portfolio search found a subtle promotion
bug. The product-integration candidate received a comparative
`prefer_tailored` audit, but its sealed critic panel also marked
`distinctiveness` as a hard failure. The search wrapper considered the audit
decision and panel completeness but ignored the separate `review.hard_fail`
field, so it could have published a relative winner that had not cleared a
non-averagable quality gate.

Portfolio-search eligibility now requires all of the following: the tailored
candidate wins the comparative audit, all four critic roles complete, and the
sealed review reports no hard failure. The wrapper records
`critic_hard_fail` in each candidate summary, and focused coverage includes a
positive candidate that is rejected when that flag is true. This preserves
the useful distinction between “better than the base” and “safe enough to
promote”; partial fit/readability concerns can remain `review`, but a failed
factuality, privacy, geometry, eligibility, distinctiveness, or other sealed
quality gate cannot be averaged away.

The post-fix Stryker rerun at
`CV/.resume_studio/benchmarks/portfolio-search-stryker-postfix-20260822/manifest.json`
completed three concurrent candidates in 388.5 seconds wall time. All three
had complete four-role Luna High panels, but none earned a material positive
comparative win; the canonical base remained primary. This is the desired
fail-closed result for this posting, not a claim that portfolio search always
improves a resume. Focused Resume Studio coverage remains 158 tests.

## 175. Resume Studio shows the decision before and after generation (2026-08-22)

The cloud control plane now exposes a compact **Posting → evidence map** on the
selected role and on a completed run. It separates candidate-role fit from the
later base-versus-tailored audit, labels title-only previews as low confidence,
and shows matched capabilities, preferred matches, explicit gaps, and the
source labels used by the private matcher. This keeps the user's choice of
tailoring mode explainable before spending a Luna run and preserves honest
unknowns when the Mac engine is offline.

Completed runs also reuse the saved ATS term inventory and review-only PDF
geometry immediately in the result panel. The downloadable PDF remains clean.
Grouped bank cards display the objective winner's preview when a rankable
version exists, while the expanded card retains the newest draft and every
version. The UI therefore treats the winner label, the visual preview, and the
comparison list as one coherent decision surface. No diagnostic map or
objective rank is a recruiter ATS score or an automatic submission decision.

## 176. Resume Studio persists queue recovery and rejects stale daemons (2026-08-23)

The local engine's executor is intentionally ephemeral, but run snapshots are
durable. On service startup, queued snapshots are submitted to the bounded
worker pool and snapshots left `running` by a prior process are reset to
`queued` with a recovery receipt before submission. Completed, failed, and
owner-review runs remain terminal and are never replayed. The default is two
full-run workers; the launchd installer accepts `RESUME_STUDIO_WORKERS=1..4`
and clamps the operational surface to that range.

The service also hashes its loaded source and compares it with the current
checkout on every health/start preflight. A stale process remains observable
so an operator can restart it, but it refuses new runs rather than silently
using an outdated evaluator/runtime contract. Queue age is separate from
status: an old `queued` or `running` record may be marked for attention, but
is not relabeled `interrupted` without an actual persisted interruption. This
keeps status, recovery, and evaluator provenance auditable across launchd
restarts. Provider subprocess groups are tracked by the parent service and
terminated during shutdown so the restart boundary also closes the usage and
process-lifetime boundary.

## 177. Resume Studio uses a graceful launchd shutdown boundary (2026-08-23)

The launchd installer now gives Resume Studio a 30-second `SIGTERM` grace
window and starts a freshly bootstrapped job without a forcing `kickstart -k`.
This is part of the queue contract: the parent first records submitted work as
recoverable, terminates its tracked Codex process groups, cancels queued
futures, and exits through a direct signal path rather than entering Python's
executor atexit join. A short launchd timeout or forced restart can otherwise
orphan provider calls or let a worker write a shutdown failure after the queue
snapshot has been interrupted.

## 178. Application Autopilot is a private, owner-confirmed browser loop (2026-08-23)

The user asked for the repetitive part of applying to be automatic while
keeping job choice and non-repetitive answers human. The public Simplify
workflow confirms the useful interaction model—profile-backed repeated-field
autofill, exact-question answer reuse, multipage assistance, and an editable
review before submission—but its public help material does not provide a
documented integration API. Job Radar therefore recreates the workflow behind
its own Chrome extension and deterministic local agent rather than depending
on an undocumented provider surface.

The first production coverage set is Workday, Greenhouse, Lever, Ashby, and
SmartRecruiters, with named adapter hints for stable labels/keys and a generic
fallback. The extension sends visible form structure to the existing
loopback-only Resume Studio service; the local agent stores approved answers,
field mappings, sessions, fingerprints, and sanitized issues under the ignored
`CV/.resume_studio/` boundary. It never receives a CV, cookie, password,
provider session, raw HTML dump, or LinkedIn data. Unknown required fields,
new essays, unknown sensitive fields, resume uploads, attestations, changed
selectors, and failed adapters become durable blockers instead of guesses.

The owner-only production control plane uses the existing least-privilege
Google Drive path but a separate app-created `Job Radar Application Agent`
folder. It mirrors machine JSON as `application-context.json`,
`application-queue.json`, and issue JSON plus readable Markdown companions.
The app UI edits context; Markdown is an export/read mirror, so arbitrary edits
cannot silently change matching behavior. A revocable, one-time Mac pairing
token lets the extension poll the private queue without exposing the owner's
session cookie. The token is stored hashed in Drive.

The queue supports explicit per-role launches and sequential batches. A blocked
role parks while later roles can continue. Approved sensitive answers may be
reused, but every proposed value is rendered in a final review card. Submit is
allowed only after the owner confirms the exact review hash, nonce, and current
page fingerprint. The approval is single-use and expires after 15 minutes;
the local agent performs a read-only fingerprint check immediately before the
extension clicks the final Submit control. A successful click is recorded as
`submitted`, and the owner UI reconciles that terminal state to the existing
application stage when it next loads. There is no unattended submission,
attestation bypass, self-modifying code, multi-user context store, or recruiter
messaging.

## 179. Permanent role-family controls remain opt-in and fail closed (2026-08-23)

The owner asked whether a strong resume should become a reusable baseline rather
than comparing every future draft only with the generic default. Resume Studio
now supports explicit, per-family controls for General SWE / Cloud, Healthcare
/ Scientific AI, ML / Research, and Data / Analytics. The cloud Resume Bank
stores only a sanitized reference in its private Drive control registry; the
local engine resolves that reference to a private run artifact and verifies the
source run is complete, owner-approved, the tailored winner, and still has both
source TeX and PDF. A missing, revoked, stale, malformed, or unapproved
reference falls back to the immutable canonical resume and records why.

The selected role control is a secondary comparison reference. It can expose
supported keyword and portfolio-signal losses or gains, but it cannot weaken
the immutable baseline's factuality, eligibility, privacy, layout, or sealed
review gates, and it cannot auto-promote historical Google/Merck drafts. Only
an explicit owner promotion creates a control; promoting another control for a
family revokes the prior active profile while retaining its history. This
keeps the idea useful when a role-family winner is genuinely better without
letting a good-looking draft become an unreviewed new source of truth.

## 180. Application queue tolerates a full Google storage account (2026-08-24)

Victor's production account had 462.91 GB of Google storage in use, including
447.5 GB of Photos. The Application Agent previously created or updated
private Drive JSON/Markdown files, so a full account made an otherwise valid
queue action fail before any role was stored. The owner-only control plane now
uses the existing private production datastore first, with the existing Job
Radar workbook's bounded `Application Agent` tab and the legacy app-created
Drive folder as compatibility fallbacks. The database row holds only one
sanitized owner state payload; it does not delete or move user files and does
not put CVs, cookies, passwords, or DOM dumps in Google or Postgres.

Application Autopilot now checks the local Resume Studio library before opening
the employer form. It reuses a safe tailored winner for the exact posting,
starts the existing AI run when none exists, waits for the persisted terminal
state, and records an immutable canonical fallback when tailoring does not
publish a safe winner. Resume-file selection still pauses for the owner because
Chrome extensions cannot silently set a local file input, and final submission
remains owner-confirmed and page-bound.

## 181. Production Autopilot uses the editable vmj Sheet, not the quota-locked mirror (2026-08-24)

The production Vercel project does not currently have `DATABASE_URL`, so the
staged Postgres fallback is not active. Victor's connected Google session was
re-authorized against the existing editable `vmj@njit.edu` workbook, and the
owner-only queue/context state uses its bounded `Application Agent` tab. The
older `victormjimenez2017@gmail.com` owner mirror remains optional tracker
history only; its full Drive account cannot be the Autopilot storage target.
Resume Studio's Markdown and generated artifacts stay local by default. The
application Sheet stores only sanitized queue/context/control-plane metadata,
never CVs, cookies, passwords, provider sessions, or DOM dumps. Sheet-tab
initialization is idempotent so concurrent Autopilot page loads cannot turn an
already-created tab into a false quota/storage error.

## 182. Pairing carries the selected private Sheet boundary (2026-08-24)

Production does not currently have `DATABASE_URL`, so a Mac extension request
does not have the owner's browser session cookie. The previous fallback tried
the expired global Google grant even after Victor re-authorized the editable
`vmj@njit.edu` workbook. New pairing tokens therefore seal the current
personal tracker metadata with `SESSION_SECRET`; the server can refresh the
same private Sheet grant when the extension presents the opaque token. The
OAuth material remains server-decryptable only, pairing revocation still lives
in the Application Agent tab, and the extension never receives a raw OAuth
credential. Legacy random tokens remain compatible while the Postgres path is
available for deployments that configure it.

## 183. Seed only deterministic canonical profile fields (2026-08-24)

The local Application Agent now derives a small reusable baseline from the
owner's ignored canonical resume on first use: name, email, phone, school, and
public LinkedIn/GitHub links when present. The paired extension mirrors those
answers into the already-selected private Application Agent Sheet so production
queue sessions do not begin with an empty bank for fields the owner has already
authored.

This is intentionally narrower than general resume extraction. Essays,
attestations, work authorization, unknown sensitive choices, resume-file
selection, and final submission remain owner-gated. The browser banner therefore
describes a pause for owner action—not a runtime error—while preserving the
fail-closed behavior for anything that cannot be answered deterministically.

## 184. Recover orphaned browser queue items (2026-08-24)

The paired extension treats its browser-tab map as a runtime cache, not durable
state. When Chrome or the extension restarts, an item left in opening/filling
must either reattach to an already-open application URL or return to queued;
it must not remain falsely active forever. New tab creation also verifies the
returned tab URL and explicitly updates it when Chrome created an about:blank
tab first. Submitting items are never requeued by this recovery path.

## 185. Never leave a queued role active on an unverified tab (2026-08-24)

Chrome can report a newly created tab before its navigation is visible to the
extension. The executor now creates the tab first, explicitly navigates it,
waits for Chrome to report a real web URL, and removes the tab if navigation
fails. A tracked about:blank tab is repaired on the next sync; a matching
 already-open employer tab is reloaded so a stale content script from before an
 extension restart cannot be mistaken for a live attachment. If repair still
 fails, a role without a live application session returns to queued, while a
 role with a live session is marked failed rather than silently duplicated.
An opening/filling map entry without an attached content session is trusted
only for a short navigation grace period, so a worker cannot keep a role active
forever merely because its in-memory tab map survived longer than navigation.

## 186. Fail closed on stale postings (2026-08-24)

Application queue payloads preserve the posting lifecycle status and reject new
queue requests for roles already marked expired or filled. If a previously
queued role reaches an employer or handoff page that explicitly says the job is
not found, has closed, is filled, no longer exists, or is no longer accepting applications, the Mac agent records a
failed queue state before starting Resume Studio and stops before filling. This
avoids treating a dead listing page as an active application and leaves the
owner a clear reason to refresh or skip the role. Queue writes expose an
in-progress control state, and Stop/Skip is authoritative: terminal cloud state
detaches the corresponding browser executor so later local session sync cannot
reactivate it.
Unavailable-page detection is not only an initial preflight: it precedes every
form plan so late-rendered ATS tombstones fail the active session as well.
The Autopilot candidate picker excludes terminal current postings before a
queue request is possible, while server and employer-page lifecycle checks
remain defense in depth.

The executor's queue alarm is treated as recoverable runtime state. Every
service-worker load, extension install/reload, and Chrome startup recreates the
alarm and requests an immediate sync; progress must not depend on the owner
opening the extension popup after a restart.

Application attachment is a single-flight operation at both boundaries. The
content script serializes DOM scans, and the worker shares one resume/session
promise for every tab. ATS mutation bursts must never create parallel sessions
or let retention pruning invalidate the session ID held by the page.

A terminal Resume Studio run is also idempotent per application queue item. If
its safe winner is the base version, recovery uses the immutable canonical
resume; it does not reinterpret that reviewed outcome as missing and launch an
unbounded sequence of duplicate tailoring runs.
Engine recovery enforces the same invariant: a queued/running run sharing an
application queue id with a terminal run is marked superseded and is not
resubmitted.

## 187. Resume profile extraction excludes template metadata (2026-08-24)

Only rendered, owner-authored canonical resume content may seed reusable
application answers. LaTeX comments and template attribution URLs are excluded,
and an existing canonical-derived answer is refreshed when the canonical source
changes. The paired extension may replace the same canonical answer in the
private Sheet when its value differs; owner-created noncanonical answers are
never overwritten by this repair.

Choice controls are also conservative: radio buttons and checkboxes remain
owner decisions even when an option label resembles a reusable profile field
such as LinkedIn, Website, or a location. After an extension restart, blocked
or review-ready work may reattach only to the most recently used exact-match
posting tab. It
must not create a duplicate tab or hold later queued roles behind a parked item.

## 188. Reuse explicit choice answers and show only real blockers (2026-08-24)

Victor wants the application loop to remember repetitive owner decisions while
leaving genuinely personal or role-specific work for him. The private context
bank therefore supports exact option matching for native radio/checkbox/select
controls and ATS button groups such as Ashby's Yes/No controls. A stored answer
is still explicit owner approval; the deterministic agent never invents a
choice from a resume or from a category alone. Optional demographic controls
remain non-blocking when no approved answer exists, while required
work-authorization, sponsorship, essay, resume-file, and other unknown fields
still pause the queue. A fallback answer is represented as private metadata and
is suppressed whenever its preferred option is present in the same control
group. The Autopilot UI groups remaining blockers by decision type, gives each
one a readable answer area, and states that banked repetitive fields were
handled automatically. Sensitive answer values remain local/private and are
not committed to the repository.

## 189. Bank confirmed form answers and exact written responses (2026-08-24)

The owner confirmed additional repetitive application answers and asked that
the remaining custom questions be handled from the private Resume Studio
context. The local bank now stores Anchor Days, LLM experience, a personal LLM
project, Newark, NJ, May 2027 graduation, and undergraduate/bachelors degree
answers. It also stores source-backed answers for the active Notion AI
experience and AI technology prompts. The Notion motivation response is
explicitly non-reusable and tied to that employer question, so a plausible
answer is not silently copied into another company's application. The agent
continues to stop for genuinely new or ambiguous questions, resume selection,
attestations that are not explicitly approved, and final Submit confirmation.

## 190. Application artifacts stay local while execution becomes concurrent (2026-08-24)

Application Autopilot consumes Resume Studio's selected artifact instead of
turning a known PDF into an owner blocker. The loopback service returns the
exact tailored PDF; when tailoring has no safe winner, Victor's explicitly
authorized Google, NVIDIA, and Merck references are selected by role signal
before the immutable canonical base. PDF bytes never enter the cloud control
plane. The Chrome extension constructs a browser `File`, assigns it to the
visible upload control, and records the filename in the review state.

Phone batches are bounded to three active application tabs. Blocked and
confirmation-ready roles preserve their local tab/session but do not consume
an execution slot, and a durable retry timestamp lets the phone ask the paired
Mac to rescan after a manual step. Production exposes a per-role stage strip,
resume selection, employer link, blocker text, and final review state.

Role-specific essays and personal responses use Victor's installed
`warm-scholarship-essay` skill through the existing local Codex subscription
lane. The model receives the exact employer prompt and limit plus private,
claim-authorized context. Generated answers are non-reusable by default; when
the evidence is insufficient, the role remains blocked with the smallest
missing fact instead of a fabricated response.

Single-choice ATS groups are resolved as one decision. An approved option must
match the rendered option value itself, not merely the shared group question;
once selected, sibling radio/button options are alternatives rather than new
blockers. Sensitive choice answers may not cross demographic categories. A
review-ready row also exposes a page re-scan so a corrected local decision
engine can invalidate and rebuild the review without discarding the session.

## 191. Resume uploads are single-shot and validation-gated (2026-08-25)

ATS pages may render more than one file control for the same resume, and their
React upload handlers can restart validation when a new `File` object is
assigned during a later DOM scan. The extension therefore selects only the
empty required/named resume control, never overwrites an already accepted file,
and waits for a follow-up scan before clicking Next. The local session keeps a
non-error progress message such as “resume uploaded; waiting for employer
validation” so the cloud queue distinguishes a normal upload wait from a
failure. This preserves automatic execution while avoiding duplicate uploads
and premature page transitions. The loopback decision engine also rejects an
identical review-ready rescan with no field changes, so an older unpacked
extension cannot mutate the employer page while Victor is between extension
reloads; a changed field still rebuilds the review.

## 192. Application status banners are singleton, wrapped UI (2026-08-25)

Reloading an unpacked content script can leave an older instance alive in an
already-open employer tab. Every status update therefore reuses the canonical
banner node, removes duplicate nodes, and applies explicit block wrapping and
line spacing. This keeps preparation, upload-validation, and blocker messages
readable while preserving the underlying pause/resume state machine.

## 193. Choice plans fail closed and review groups are compact (2026-08-25)

Generic employer questions frequently reuse short labels such as `Yes` and
`No`. A choice planner must therefore restrict reusable answers to the field's
inferred category; otherwise a saved sponsorship or authorization answer can
produce two fills for an unrelated attestation and make the browser oscillate
between alternatives. The extension also rejects conflicting fills for one
choice group without clicking either option. Owner-facing review and blocker
surfaces collapse radio, checkbox, button, and duplicate resume siblings into
one question, while preserving raw field IDs and values for final page-bound
verification.

## 194. Use a popup-only extension self-reload (2026-08-25)

The unpacked Chrome extension sometimes needs a worker restart after code or
runtime state changes, but navigating to `chrome://extensions` is not a safe
automation dependency. The popup now exposes a controlled **reload extension**
action. The background worker accepts it only from its own extension UI or the
origin-checked Job Radar page,
acknowledges the request, waits briefly for the response, and then calls
`chrome.runtime.reload()`. Module startup recreates the queue alarm and performs
the normal immediate sync. Sync failures do not auto-trigger reloads, avoiding
loops that could conceal expired pairing tokens, quota limits, or real cloud
errors. The first load of a changed unpacked source still requires one manual
Chrome reload; subsequent worker restarts use this path.

## 195. Relay owner Autopilot controls through the installed content script (2026-08-25)

The Chrome connector can operate ordinary Job Radar tabs but cannot operate
Chrome's internal extension pages or popup surface. To keep the workflow
controllable without raw debugging, the owner-only Autopilot page now sends a
narrow command through the already-installed Job Radar content script. The
background worker accepts only exact production Job Radar origins and only
reload, queue-sync, or pairing-storage commands. The page exposes **sync Mac**,
**restart extension**, and **send pairing to extension** controls with visible
timeouts and errors. The bridge does not allow form filling, submission, or
arbitrary extension API calls, and the production origin is checked again in
the worker because content-script messages are not a trust boundary.

## 196. Preserve real file state and circuit-break repeated application scans (2026-08-26)

Resume planning must use the employer page's actual file values. Marking every
file input as if it already contained the selected PDF prevents the upload
selector from finding the required control and can conflate Resume with a
cover letter. File targeting is now a separately tested pure extension helper:
it prefers an empty required/named resume input, treats accepted resumes as
terminal for upload, excludes cover letters and supporting attachments, and
fails closed when multiple unnamed controls are ambiguous. The local planner
classifies required cover-letter and supporting files separately so they remain
visible blockers instead of receiving the resume.

Provider rerenders can still alternate otherwise valid choices. The content
script therefore opens a recoverable circuit after 12 scans of the same form
structure within 45 seconds, records the tab as blocked, and requires one
explicit retry before scanning again. Owner Autopilot controls also serialize
pair, sync, and restart actions, show their busy state, and combine pairing
renewal with queue recovery in one explicit **pair & sync Mac** action.

## 197. Resume outputs use owner/company names and a curated local folder (2026-08-27)

Victor needs generated resumes to be recognizable in an application file picker
and easy to find after a batch run. Every new primary PDF therefore uses the
stable `victor_jimenez_<company>.pdf` convention regardless of tailoring mode;
the internal generation lane must not leak into the filename. Legacy run
directories remain intact for audit and recovery, but a local export keeps one
newest usable primary PDF per company in `CV/tailored/`, with an index recording
the source run and review status. Failed attempts and diagnostic candidate PDFs
are not exported. The export defaults to the recent window and supports an
explicit all-history mode, so cleanup does not silently destroy private run
history.

## 198. Resume Bank reuse is deterministic, approval-gated, and prompt-bounded (2026-08-27)

An existing good resume should remain useful when provider quota is exhausted,
but a prior posting's objective score is not transferable evidence that it is
best for a new role. Resume Bank therefore hashes and deduplicates reusable
local PDFs, excludes failed and canonical-base-winning runs, and assigns a new
target-specific offline fit score from role track, role family, title overlap,
detected target-term coverage, sector, and artifact approval. The offline
tailor selects an existing PDF without rewriting it or calling a provider and
stores a target-company-named copy plus a provenance receipt under
`CV/tailored/offline/`.

Automatic application fallback may reuse only an explicitly owner-approved
tailored winner. Review-pending and legacy-unverified artifacts remain visible
through an explicit inspection flag but cannot silently become application
fallbacks. The old company-name heuristic that treated NVIDIA, Google, or Merck
runs as implicitly approved is removed. Historical resumes are not bulk-added
to Codex prompts: doing so would increase latency/tokens and risk propagating
stale wording. The immutable resume and authorized evidence graph remain the
authoring source of truth, while one explicitly promoted approved role-family
artifact may continue to serve only as a bounded comparison control.

## 199. Notion To-tailor batches use the synced tracker and the existing protected Workshop (2026-08-27)

The owner-only platform now has a **Tailor all To tailor** action for the
Notion workflow. It operates on the latest repository-synced tracker state,
includes every current non-terminal `to_tailor` role, preselects the complete
set, and requires an explicit confirmation because the resulting private runs
can consume meaningful Codex allowance. Queueing creates durable private
drafts only; it does not infer an application, mark a role Applied, or submit
anything. The cloud queue is capped at 500 items and cloud writes are
serialized so concurrent browser requests cannot lose Drive JSON entries.

The platform's resume editor is the existing local Workshop opened through the
Resume Bank's **Edit resume** button. Manual line edits are provider-free and
render a new private revision; AI suggestions are optional and remain subject
to source/evidence gates. The original PDF, immutable canonical resume, and
source graph remain unchanged. Saved artifacts without a content plan are
explicitly non-editable rather than routed through an unsafe PDF-to-source
conversion. Vercel does not query Notion live; stale tracker state requires the
existing sync/backfill path with `NOTION_TOKEN`.

## 200. Scope written answers and keep database fallback independent of Drive (2026-08-28)

Two final Autopilot boundaries were tightened after exercising the queue and
cloud runtime. First, an `essay` or `cover_letter` answer is never reusable
merely because it is present in the context bank. Only an answer tied to the
current local application session can be pasted into that exact employer
form; otherwise Resume Studio must generate it through the installed
`warm-scholarship-essay` skill using the exact prompt, private evidence, and
owner-provided `essay_context`. This prevents an old employer-specific answer
from leaking into a new application while retaining the user's reusable
choice/profile bank.

Second, the staged Postgres adapter is a complete storage backend, not a
Drive-backed mode. Its single sanitized application-state payload must not
attempt to write Drive JSON or Markdown companions without a Drive folder.
The legacy Drive backend continues to publish readable mirrors, and the
production Sheet backend remains the current `vmj@njit.edu` path. The runtime
regression test now exercises two queue-scoped written contexts, a reusable
global answer, and their distinct cloud IDs; the full repository suite remains
green.

## 201. Persist job snapshots sparsely and stop before GitHub's blob limit (2026-08-28)

The production crawl reached GitHub's 100 MiB per-file limit even though the
snapshot was already serialized as compact JSON. The failure happened after a
successful discovery pass, and the generic push-race retry rebuilt the same
oversized file until the workflow timed out. This made the committed datastore
unavailable for new discoveries without any scoring or crawler bug.

Generated job records now omit only reconstructible defaults (empty optional
text/collections, false flags whose readers already default false, the normal
open lifecycle value, and the default new-grad profile). When
`score_dimensions_raw` exactly equals the displayed dimensions, only the
displayed copy is stored; a disabled score section still persists the distinct
raw values. Loading remains backward-compatible and no job, score reason,
posting evidence, lifecycle event, or nondefault value is removed.

`state.save` also refuses to replace a generated jobs snapshot above 95 MiB,
leaving a safety margin below GitHub's hard 100 MiB blob boundary and
preserving the prior file on failure. The limit can be lowered for tests or an
emergency diagnostic with `RADAR_MAX_JOB_SNAPSHOT_BYTES`; raising it above the
repository host's limit is not a production recovery strategy. Continued
growth beyond this margin requires an explicit state shard or the verified
Postgres cutover rather than another serialization shortcut.

## 202. Gate releases on tests and recover cancelled automation (2026-08-28)

The production Vercel workflow previously deployed on a source push in
parallel with the test workflow. A real run promoted a platform commit while
the repository-wide tests for that same commit were failing. The deploy now
starts from a successful `tests` workflow run (manual dispatch remains
available only on the production branch), checks out the tested SHA, and
verifies an exact build-SHA marker in the friendly alias response. A static
feature-string check is not sufficient evidence that the intended build is
live.

The radar has also exceeded its crawl timeout repeatedly. Workflow recovery
now treats cancelled/timed-out runs as actionable, reruns the complete run
when no failed jobs exist, and escalates after one retry. Failure issues use
paginated repository queries, so the 100-issue API page cannot create duplicate
repair issues in this repository's large public issue backlog. Frequent
generated-state writers re-run their idempotent operation from a fresh remote
snapshot after a push race instead of rebasing generated JSON.

## 203. Cloud Resume Studio connects to an already-running Mac engine (2026-08-29)

The production Resume Studio page now attempts the private engine's exact-origin
loopback API when the page loads. This matches the intended operating order:
start the launchd-backed Mac service first, then use the cloud page as the
control surface. The local service remains bound to loopback and allows CORS
only for the explicit production/Pages origins, including the private-network
preflight required by modern browsers. It exposes only the bounded Resume
Studio/application API routes to those origins; CV files and generated
artifacts remain local.

The existing nonce-verified popup bridge remains a fallback for browsers that
block direct loopback access. The cloud UI exposes a user-gesture **connect Mac
engine** action so that fallback is reliable without opening a popup during
automatic page initialization. Direct access is preferred because it works
when the engine is already running and does not require the cloud page to
create a second window.

## 204. Keep action intent explicit and split career/startup context (2026-08-29)

Feedback keeps its fixed category as the bounded scoring input and may now
carry up to 600 characters of owner-written context. The description is stored
with the event and rendered in the generated feedback report, while exact
re-submissions remain idempotent. This preserves an auditable explanation
without turning free text into executable scoring instructions.

Career stage is an ordering tier separate from hard gates: explicit new-grad
roles and technical programs come first, then early-career-compatible roles,
then other retained roles. The tier is persisted with a reason and is applied
consistently to the active dashboard, issue board, daily best, email batch, and
platform list; it cannot make an ineligible or off-field posting alertable.

Startup stage is a separate, cited company-context signal. Only a
`size_stage` claim with source IDs is classified; early-stage and late-stage
startups receive a bounded signal, while non-startups and unavailable/ambiguous
claims stay neutral. The platform exposes this evidence, confidence, source
IDs, filter, and startup-priority sort independently from the general score.

Browsing is not consent to track: opening details, Resume Studio, or the
external application/Agent flow no longer adds a role to Notion or the local
application pipeline. The owner must use the explicit Save/To apply action;
marking a confirmed submission Applied remains an explicit action as well.

The Jobs location control is presentation-only over the existing captured
locations. United States expands into states; non-US locations are selectable
by country; and the drawer shows all locations on multi-location postings.
This avoids changing crawler queries or location ingestion while making the
owner's filter choices auditable.

## 205. Retire the duplicate GitHub Pages surface (2026-08-29)

The repository's legacy branch-backed GitHub Pages site is retired. Vercel is
the supported production platform because it serves the canonical `webapp/`
frontend together with the OAuth/API backend; the Pages copy was a stale,
static duplicate that required a second public door and a byte-for-byte mirror
maintenance rule. The repository Pages setting is disabled, the `docs/`
static mirror and `.nojekyll` marker are removed, and the extension/Resume
Studio origin allowlists no longer trust `victorjimenez3.github.io`.

This supersedes DECISIONS #27's two-door arrangement for Victor's repository.
The tokenless fallback remains as a defensive behavior when a non-production
static host lacks the Vercel backend, but this repository no longer publishes
or documents a GitHub Pages deployment. Existing Vercel aliases, repository
state, Actions crawls, and issue-based workflows are unchanged.

## 206. Resume Studio adds a local-only Overleaf-style project workspace (2026-09-01)

Resume Studio now has one dependency-free workspace component shared by the
localhost service and the owner production page. The service performs a
non-destructive logical migration: protected canonical/master/history/TLDP and
tailored-run entries are read-only views over the existing CV tree, while new
private projects live only under `CV/.resume_studio/projects/<id>/` with
`project.json`, `source/`, `assets/`, `generated/`, and append-only `history/`.
Raw editing is restricted to active managed projects. File validation rejects
traversal, symlinks, executables, unsupported extensions, and the bounded file,
text, count, and project-size limits. Saves carry the previously read SHA-256
and return a conflict instead of overwriting an external change.

Compilation stages an immutable snapshot and invokes installed Tectonic with
`--untrusted`, a sanitized environment, bounded timeout/output, and private
artifacts. Every distinct save/build and every restore is retained; restoring
creates a new revision and never deletes newer work. Workspace PDFs are marked
`workspace_draft` and cannot flow into Resume Bank, approval, Autopilot, or
application fallback automatically.

Project APIs require a short-lived in-memory capability and are deliberately
excluded from ordinary cross-origin CORS. The production page uses the
existing nonce-verified popup bridge, while offline cloud Resume Studio keeps
the synced Resume Bank PDFs and disables project editing/compilation. Project
source, filenames, manifests, histories, and local absolute paths are never
sent to Vercel or Google Drive.

## 207. Keep scheduled delivery below generated-state limits (2026-09-01)

The recurring radar, score-maintenance, and sponsorship-refresh jobs can rescore
the full historical board. Startup-stage evidence is a cited projection of the
company research cache, so `jobs.json` now persists only the compact stage and
score fields; the frontend and other delivery surfaces hydrate the citation from
`company_research.json`. The existing fail-closed snapshot-size guard remains in
place. Web actions stage optional feedback mirrors only when present, and ChemE
workflows assign the repository owner because `ak2943` is not assignable while
the intended mention remains in the issue body. No credentials or crawler
semantics change.

## 208. Cache research during multi-row issue delivery (2026-09-01)

Master-board and batch issue rendering can format thousands of rows in one
process. Company context is shared evidence, not row-specific state, so load
`company_research.json` once per delivery render and pass the records through
the formatter. This preserves citation hydration while avoiding repeated large
JSON reads that could consume the workflow timeout. The cache remains scoped to
the process and does not change crawler or scoring behavior.

## 210. Restore role-first, company-aware tailoring for every enhanced run (2026-09-02)

The original Resume Tailoring Playbook's process is the product contract: read
the posting, identify the capabilities required to succeed, separate exact ATS
terms from broader responsibilities, compare those requirements with Victor's
authorized work, and then make meaningful portfolio, bullet, or Skills changes
with an explicit tradeoff. This requirement-to-evidence pass must not be
reserved for Unchained generation; AI tailor and Take-the-wheel now run the
same bounded planner before authoring. They may remain conservative about
rewriting, but a shallow keyword overlay is not an acceptable substitute.

The planner also receives a source-labeled company dossier and a deterministic
set of ideal evidence/project surfaces. Company context is routing only and
cannot authorize candidate claims. When the employer is medical, healthcare,
pharma, biotech, or biomedical, verified medical assignments should beat a
generic project when they provide equal-or-better role proof; domain matching
must never force irrelevant wording or invent healthcare outcomes. The private
run persists `tailoring_brief`, the normalized `generation_strategy`, and the
company-context safety receipt so the decision is reviewable.

## 211. Retire the Simplify clone and use a Simplify-first finisher (2026-09-02)

Simplify Copilot already owns the fast, broad autofill surface, and its
official help documents expose a browser-panel action rather than a public CLI
or trigger API. The production Job Radar surface therefore no longer presents
itself as a competing Simplify clone. The owner queue opens the official
employer application, starts Copilot's visible `Autofill This Page` action when
the panel is reachable, and otherwise waits briefly before continuing without
clicking an unrelated control.

The local Job Radar extension remains valuable as a bounded finisher: it
starts a lightweight session immediately, prepares the exact Resume Studio PDF
in parallel, fills only fields Copilot left blank, writes role-specific
responses through the installed writing skill, and preserves queue state for
phone review. A reusable source preference selects the employer career site or
company website option for “how did you hear about this opportunity?” groups;
it cannot select LinkedIn merely because it is a short sibling option. Submit
and genuinely unknown facts remain explicit owner decisions.

## 212. Hybrid Simplify + Job Radar Autopilot (2026-09-02)

Queueing now authorizes one exact-once automatic submission by default; an
owner can select **Review first** for a durable page-bound review. Simplify is
the fast first pass, invoked through its installed `Alt+Shift+F` command from a
restricted native-messaging host. Job Radar owns deterministic reconciliation,
resume validation, role-scoped writing, provider-specific final-control
validation, and the phone-visible receipt. Up to three application tabs may run
concurrently, while a global shortcut lock prevents focus races.

The attached mass-apply PDF is the default byte-verified asset
`mass_apply_2026_09_02`; tailoring is an explicit per-role opt-in and always
falls back to that asset. Resume bytes stay on the Mac. When configured,
managed Postgres stores one sanitized application row per queue item and
append-only events with monotonic revisions, leases, and worker heartbeats;
Google Sheet/Drive remains a compatibility fallback rather than live queue
state. This removes Drive quota from the critical path while preserving the
existing private storage recovery path.
## 217. Keep alert-producing crawls below the GitHub snapshot limit (2026-09-09)

The scheduled crawl was repeatedly failing at the 95 MiB safety guard after
rescoring the growing job registry, so the separate email-batch workflow could
only report “no unsent alerts.” The JSON writer now removes only values that
are reconstructible defaults: zero score dimensions, duplicate/primary source
provenance, and zero DOL withdrawal counters. Human-readable score reasons,
all nonzero score dimensions, lifecycle evidence, and nonzero sponsorship facts
remain in the row. This restores crawl publication without raising the hard
GitHub blob boundary or introducing a second datastore format.

## 218. Shard terminal posting ledgers to keep crawls publishable (2026-09-20)

The job registry continued to grow until even the compacted snapshot crossed
the GitHub blob safety guard after a successful crawl. Keep every posting in
`state/jobs.json` for lifecycle and current-score lookups, but remove verbose
`score_reasons` only for scored terminal postings from that primary artifact.
Write those complete terminal records to the generated
`state/jobs_history.json` shard in the same save operation. The state loader
merges the shard on read, preserving the existing audit and alert behavior for
Python callers while the web-facing primary JSON remains below the publishing
limit. Manual and open postings retain their reasons in the primary file.

## 219. Keep Best Match time windows tied to discovery and explicit action (2026-09-26)

The classic Jobs board has two ordering modes: Best Match and Newest posting.
Startup stage remains an explainable filter and row signal, but it is not a
ranking mode. Best Match lookbacks use the newer of the source-reported
`posted_at` and the radar's `first_seen`, then use that same normalized
freshness value as the final tie-break after career priority and score. A role
can bypass the lookback only when it is explicitly in the pipeline or Maybe
list. The prior implementation treated any private `web_state.jobs` notes row
as tracked; opening a drawer creates that row, so viewed stale roles leaked
into every short window. Removing that coupling keeps browsing and filtering
independent while preserving deliberate owner action.

## 220. Make Best Match lookbacks strict posting-age filters (2026-09-27)

The 2026-09-26 discovery-based lookback admitted roles whose displayed
posting dates were outside the selected window: in the current snapshot, 36
of 42 score-45+ roles admitted to a 24-hour window had older posting dates.
Use the normalized source `posted_at` as the Jobs lookback, visible age, and
freshness tie-break; use `first_seen` only when the source date is absent or
invalid. Exclude future dates from past windows. A selected window applies to
saved and Maybe roles as well, since Pipeline is their persistent home. The
all-time option must mean all open roles that satisfy the other Jobs filters,
without a hidden one-year cutoff. This favors an understandable, reproducible
posting-age filter over newly discovered copies of older listings.

## 221. Keep the classic Jobs board responsive as the registry grows (2026-09-28)

Keep search, sort, Best Match time, and result count visible while placing
less-used filters in a collapsible section with individually removable active
chips. Cache parsed role, location, posting-age, and other stable job facts per
lane snapshot; read mutable tracker and company-research state at filter time.
Filter the cached entries in one pass, debounce text search, and render 50 rows
per page. Load the selected lane first and fetch the other lane only when
opened. This keeps filtering quick without making the index stale when private
tracker or research context changes.

## 222. Keep terminal summaries in the primary snapshot (2026-09-29)

The scheduled radar repeatedly completed discovery and scoring but could not
publish when `state/jobs.json` exceeded its 95 MiB safety guard. The existing
`jobs_history.json` already retains complete terminal posting records, so
keep only listing, lifecycle, and score summary fields for scored terminal
postings in the primary snapshot. Python overlays matching history records on
read; the classic History tab and closed-posting drawer load full records on
demand, as does the legacy job-detail API. Open and manual rows stay in the
primary snapshot. A crawl that loses a push race checkpoints and reconciles
the history shard alongside new discoveries, preserving their audit records.
Do not raise the GitHub blob limit to accommodate future growth.

## 223. Rank engineering reputation and evidenced teams without stacked prestige (2026-10-05)

Victor requested conventional company recognition beyond employer size, a
healthcare preference, a fintech downweight, and less inflated, team-dependent
scores. Rules v15 replace marquee + goal + culture fit + company momentum with
one bounded reputation prior. Reviewed policy bands contribute 10/12/16 raw
utility points; source-grounded research can supply 8/12 for other employers
only when the referenced source IDs resolve. Unknown is neutral, not low
quality. Company scale, company-wide pace and technical marketing, SHPE
attendance, and the composite culture-fit score remain context, not extra
prestige points. Favorite labels no longer override scores, including Google's
historical automatic 100. Internship scoring stays independent.

Research basis: [The Pragmatic Engineer's engineering talent-market analysis](https://blog.pragmaticengineer.com/software-engineering-salaries-in-the-netherlands-and-europe/),
[Levels.fyi's 2025 compensation report](https://www.levels.fyi/2025/),
[Figma's LiveGraph engineering account](https://www.figma.com/blog/livegraph-real-time-data-at-scale/),
[NVIDIA's systems-engineering rotation](https://jobs.nvidia.com/careers/job/893397529283),
and [Intuitive's multiport engineering teams](https://careers.intuitive.com/en/career-opportunities/engineering/multiport-engineering/).
These support technical work and talent-market standing, not objective numeric
prestige ratings; the chosen bands are explicitly our policy. Pay is
corroboration, not a second employer-pay bonus.

Team responsibility evidence contributes technical depth +3, ownership +3,
and mentorship +2; title alignment and those signals together cap at +10.
Short matching responsibility excerpts are retained under
`posting.ranking_evidence`, without persisting the full job description or
making an LLM mandatory. Benefits, company boilerplate, qualifications, and
negated duties cannot substitute for team evidence. Existing roles can gain
missing excerpts from exact-URL sightings or the normal bounded posting fetch;
absence stays neutral and does not trigger an unbounded backfill. Crawl,
rescore, enrichment, and the local Studio projection consume the same evidence.
Posting experience, education, and sponsorship checks retain their authority.

Healthcare +6 and fintech/financial-services -5 are separate mission
preferences. A specific team domain takes precedence over a broad employer
sector; conflicting team domains fall back to the employer sector. Explicit
fintech aliases are classified before the broad big-tech bucket, including on
stored-job rebuilds. Mission caps at +6, positive personal signals at +5, and
learned sector preferences cannot reverse an explicit negative sector weight.
Salary ranking uses the published lower bound, annualizing hourly/monthly pay
without guessing currency conversion or upper-bound-only offers. Calibration
stays fixed, not percentile-based, and eligibility gates remain unchanged.

Same titles are not evidence of the same team: tying variants now requires a
shared posting URL/family and matching dimension evidence. Repeated diversity
passes must be idempotent; a stored sibling deduction is applied only once.
Best Match was already the production default and remains so, while saved
Newest choices survive. The drawer explains signed preferences, conservative
pay, and the distinction between company recognition and verified team work.

## 224. Patch test dependencies rather than bypass the production audit gate (2026-10-06)

The ranking release's online npm audit found newly published high/critical
advisories in the existing frontend development dependency graph. Victor
explicitly approved the prerequisite dependency update and production release.
Vitest is pinned to 4.1.11 (released August 18), which supports the existing
Node 24/Vite 7 setup and removes the vulnerable Tinypool path. Compatible
brace-expansion and source-map-js patches are locked through npm. The
source-map-js 1.2.2 security fix was released September 30; it is used despite
being just under seven days old because it is the available patch for the
release-blocking advisory. No audit severity threshold, security policy,
workflow gate, or application runtime dependency was relaxed to publish.

## 225. Make internship ranking prestige-led and prepare the 2027 co-op lane (2026-10-08)

Spring and Winter 2027 roles need to be easy to separate from Summer 2027, so
the internship Jobs filter exposes those two start windows. Structured source
terms are retained when the title does not name the season. Broader public
coverage adds ApplyGuy's structured internship board and Aprameyak's off-cycle
table alongside the existing feeds; their direct application links also seed
the existing ATS company discovery loop. Public `@zero2sudo` posts were used
as research leads for co-op and employer discovery, not as a crawler or
credential-dependent runtime source.

Victor asked for the internship ranking to reflect employer prestige first.
Prestige tiers now dominate the smaller pay, work, student-eligibility, and
freshness dimensions; Pinterest sits in the top recognition tier. Healthcare
receives +4 and fintech/banks -4. Defense employers and clearly defense-focused
postings receive a -70 raw penalty and final score cap of 12. They remain
stored and auditable for review. The internship rules stamp advances to v7 so
the scheduled rescore path rebuilds existing rows under the new rubric.

Internship notification email remains a separate batch, with the existing
owner toggle preserved. Missing preferences now default to enabled so the
separate four-hour batch can deliver without combining it with new-grad mail.
## DECISION #226 — Internship email batches are Spring/Winter 2027 only (2026-10-08)

Victor wants internship email notifications limited to Spring/Winter 2027
co-ops and internships. The internship batch selector therefore requires
explicit January 2027 term evidence from the parsed eligibility, source term,
or title. Summer 2027 and unknown-term roles remain available in the Jobs UI
but are excluded from internship email batches.

## 227. Keep terminal summaries limited to history-list requirements (2026-10-20)

The scheduled radar and its automatic retry repeatedly completed discovery and
scoring but failed to save a 100,124,777-byte primary snapshot against the
99,614,720-byte guard. Terminal summaries still duplicated ranking and source
metadata already stored in full in `jobs_history.json`. Keep only
the listing identity/link, displayed score, lifecycle dates/reason, owner archive
metadata, and score-version stamp in the primary terminal summary. Python reads,
the classic History tab/drawer, and the legacy detail API restore the full
matching history record through their existing hydration paths. Open and manual
records retain their existing format; all scoring reasons remain auditable.

Resume Studio and the legacy database importer now use the same path-based
history-aware reader instead of reading primary JSON directly. This preserves
terminal source-derived public IDs, posting facts, and scoring metadata during
imports and prevents needless Studio rescoring. Studio's score-projection cache
also includes the history shard timestamp so updated archived facts become
visible without restarting the local service.

On the 77,157-record production snapshot, a temporary-directory save reduced the
primary file from 98,410,720 to 93,037,262 bytes, providing 6,577,458 bytes of
headroom. The complete load/save/load round trip preserves every job record and
score reason. Keep the 95 MiB guard and existing production datastore; future
growth still requires sharding or the separately verified database cutover.

## 228. Bound job details, preserve real requisitions, and make discovery evidence-aware (2026-11-03)

The reliability and discovery overhaul keeps the repository datastore and
classic UI, but moves verbose job detail behind deterministic provider-aware
references. Each lane uses 256 SHA-256 hash-prefix shards under
`jobs_details/` or `intern_jobs_details/`; pointers carry a schema version,
key, shard path, and canonical record signature. The primary snapshot stays
lightweight, each shard has an 8 MiB guard, and the existing drawer fetches and
verifies only the one shard needed. This is a bounded-file boundary, not a
claim that the repository can grow without limit or that a future database
cutover is unnecessary.

The generated migration consolidated 2,589 duplicate new-grad records and
4,136 duplicate internship records, preserving aliases and owner references.
Rescoring the 81,961 surviving new-grad records produced 907 alert-eligible
rows and an 83,166,228-byte primary, with 16,448,492 bytes below the unchanged
95 MiB guard. Its largest shard is 535,463 bytes. The internship lane retains
32,298 records in a 39,644,806-byte primary. Both lanes pass score-health.
Compact gate summaries preserve list exclusions before details load; terminal
summaries retain four recent lifecycle events and the shard keeps the full
ledger. These are verified release-branch measurements; publication and the
first live crawl are recorded in the existing CLI handoff.

Posting identity is now provider-aware and retains provider URLs, source
variants, aliases, and lifecycle provenance. Distinct real requisitions remain
distinct when same-label or fuzzy matches have different provider identities or
ambiguous destinations. Exact, verified families may still consolidate their
locations and alternate links, but the P0 boundary is explicit: no fuzzy
algorithm promises a 100% duplicate-free registry, and an ambiguous different
real requisition must not be merged merely to improve the count.

Main new-grad Rules v16 separates required experience floors from preferred
experience and requires employer-backed evidence for an alert. Source-only
leads, cohort/community listings, and description-free technical rows remain
review/cohort material until employer evidence is available; they do not become
alerts by title or source reputation alone. Internship eligibility and its
separate lane remain isolated. Existing score and demotion reasons stay
auditable, and optional AI remains additive rather than a crawler dependency.

Registry rotation orders by the oldest polling attempt, including failed
attempts, so a stale company cannot be starved by successful recent polls.
Alert and batch delivery resolves aliases, uses current state and latest
evidence, recovers durable crash markers, and keeps new-grad and internship
lanes separate. Batch workflows check hourly (the internship schedule is
offset), while the delivery policy is unchanged: minimum three roles, maximum
wait twelve hours, or urgent score 92. A delivery error remains visible rather
than silently becoming a successful run.

Bounded public discovery adds Headcount's engineering and data/AI sections and
YubHub graduate engineering, each capped at 100 rows; YubHub rows retain the
attribution **Data by YubHub** ([yubhub.co](https://yubhub.co)). An anonymous
public zero2sudo Notion feed is enabled for review-only, source-only leads and
capped at 25 rows. Instagram login is inaccessible, so there is no automatic
Instagram scraping; LinkedIn remains unscraped and optional public search
queries now use the dynamic candidate graduation year (currently 2027).

Resume tailoring is not re-scoped. Only the shared snapshot reader and cache
were corrected so Resume Studio can read compacted/history-backed records
without stale projections. Advancing generated main snapshots from v15 to v16
requires a separate generated-state rescore/migration commit. The code is ready
for that operation, but publication and live verification remain pending; do
not describe this decision as final production validation. A prior validation
baseline is 645 passed and 3 skipped.

## 229. Patch the frontend dependency advisories before publication (2026-11-03)

The release updates Better Auth from 1.6.29 to 1.7.7, Vite from 7.3.6 to
7.3.7, Zod from 4.4.3 to 4.6.6, and Vitest (including its packages) from
4.1.11 to 4.1.12. The normal install, typecheck, test, lint, build, and npm
audit checks pass with zero high or critical findings. Twelve moderate
findings remain in the ESLint/minimatch development chain; resolving those
requires a separate dependency compatibility decision, so no audit threshold
was weakened for this release.


## 230. Keep internship discovery on the same identity and source-only boundary (2026-11-03)

The internship crawler must use the shared canonical posting identity and
persistent alias repair, including provider URL variants and distinct real
requisitions with identical labels. A migration alone is insufficient: a
later internship sighting must resolve to its existing survivor and refresh
provenance instead of recreating the removed row or alerting it again.

Zero2Sudo's public collection contains internship and new-grad leads, so both
lanes consume it and apply their own role gates. A source-only marker remains
review-only through internship annotation, persistence, and rescoring until
independent employer evidence clears it. Curator notes cannot override a
verified ATS posting. Existing Spring/Winter 2027 email scope is unchanged.

All snapshot writers must commit the primary index and referenced detail shards
together. The internship workflow retains a lane-specific checkpoint on push
races; the shared merge script reads only the selected lane, preserves upstream
records, and adds completed discoveries before rescoring. Rescore-only retries
recompute after resetting to current production. Score maintenance and DOL
sponsorship publishing stage their detail directories as well.

The first successful live crawl added 10,011 records and consumed most of the
initial headroom. Additional drawer-only audit fields now move into existing
shards, reducing a lossless 91,972-record replay from 95,211,647 to 76,563,974
bytes. API evidence scores, eligibility, priority, direct-apply alternatives,
posting filter hints, hard-gate summaries, and terminal history previews stay
in the primary. This preserves pre-drawer behavior while increasing capacity.

## 231. Keep malformed application links out of alerts (2026-11-03)

The final production audit found five historical Vansh records with malformed
Workable URLs; one early-career Trexquant role still passed the alert gate.
Both job lanes now require a usable HTTP(S) primary URL before alerting. An
invalid link retains the record for review with an explicit reason; it does
not trigger a guessed employer URL, a fabricated closure, or a silent deletion.
URL syntax validation is deterministic and does not make network access a
requirement for scoring. This is separate from career-stage eligibility: an
explicit new-grad title can establish career-stage evidence, while source-only
curator records remain review-only under the existing provenance rule.

## 232. Make internship evidence position-specific and terms usable (2026-11-03)

The internship follow-up addresses false positives reproduced in production
rules: an ordinary software job mentioning senior colleagues, an electrician
job under AI-company boilerplate, an expired Summer 2026 term, and a PhD-only
internship could all qualify. Rules v8 requires evidence about this position
and applies technical-role checks to the role rather than the company's field.
Required graduate-only eligibility, past terms, source-only leads, and ambiguous
records stay reviewable with reasons instead of becoming actionable alerts.
Prestige remains the leading ranking signal for genuine eligible internships.
The persisted eligibility label also respects the role and location gates, so
an unsupported technical role or foreign-only opening cannot remain in the
clean board merely because its title says intern. Remote within a named
foreign country does not imply US eligibility; an explicit US option remains
valid. Denmark/Aarhus and Serbia/Belgrade are added to the internship location
hints after real top-ranked records exposed those missing cases.

Versioned bounded eligibility evidence is re-evaluated during rescoring; a
legacy parser verdict is not proof. Explicit internship titles and trustworthy
source terms remain useful, while unavailable employer requirements remain
unknown. Multiple offered terms are retained, including reversed year/season
wording. Current/past status is calculated from the clock rather than stored
as a fact that can become stale. Expected graduation remains private to the
viewer and is never written into public crawler records.

The board separates current/upcoming, all-active, and review scopes. Genuine
internships with an unspecified term remain discoverable. Posting age still
limits notifications but no longer silently removes active internships from
the default browsing scope. Terms come from the data, and loading failures
offer a visible retry instead of looking like an empty board.

Headcount Labs' public engineering and data/AI internship lists add bounded
discovery with direct employer links and explicit posting dates. These lists
are discovery evidence; employer-page validation is required before their
source-only leads can alert. Preserve Headcount Labs attribution and the
ODbL 1.0 database license. Employer description text is not part of that
license. YubHub internship feeds returned server errors during verification
and are not enabled. Existing Instagram/LinkedIn access boundaries remain.

Employer checks include a bounded review backlog with retries spaced apart;
concurrent fetches do not mutate shared state. Reclassification happens after
usable employer text arrives. Spring/Winter 2027 email scope remains unchanged,
including postings that also offer another term. Crawl push recovery retains
newer board polling telemetry without replacing production board identity.
Validation and exact publication evidence are recorded in `docs/CLI_HANDOFF.md`.

## 233. Promote existing internship leads only after authoritative verification (2026-11-03)

An internship lead that was saved from a source-only feed before employer
evidence arrived must become eligible for the normal alert history after a
fresh employer-page check proves the position and its current gates. Alert
history is an event log, not a sent-receipt ledger: leaving the lead out of
history forever would lose the notification event even though the posting has
now become actionable.

Promotion therefore requires authoritative employer evidence plus the current
internship eligibility, location, URL, lifecycle, score, and term gates. The
promotion path uses the canonical stored identity and excludes prior alert
events and already-eligible roles. Delivery retains its separate alias and
durable-receipt checks. It preserves the posting's original age, lifecycle
events, score, the shared 35-candidate crawl cap, and Spring/Winter 2027
internship email scope. A lead that lacks current evidence or is too old
cannot create an alert event. Eligible candidates beyond the per-crawl cap
retain an `internship_alert_pending_at` timestamp; later crawls recheck their
current gates before emitting one event and clearing the marker. Pending proof
also expires after the posting-age window. A successful employer-page check
refreshes liveness without changing the original posting date, so a bounded
curator feed cannot expire a directly verified live role. Exact validation and publication evidence are
recorded in `docs/CLI_HANDOFF.md`.

## 234. Keep score, identity, source, and privacy boundaries explicit during the current Rules v17/9 migration (2026-11-03)

The current new-grad Rules v17 and internship Rules v9 keep list ordering
score-first. A pre-rebase isolated generated replay contained 96,376 main-lane
records and 36,861 internship records; primary outputs were 82,980,628 and
46,279,246 bytes. Identity/location-drift checks reported zero duplicates or
drift, and 316 application records were unchanged. Final storage is being
regenerated after the remote rebase, so those are not final publication
measurements. Goal labels and career-stage
priority do not override the score. `evidence_score` is the nonpersonal
company/posting evidence score; the final personalized score applies only bounded viewer
preferences and learned signals. Both profiles use healthcare +3 and finance
-2. Healthcare comes from a recognized healthcare company or posting-scoped
healthcare-team proof; a general tech employer requires the team proof.
Recognizing J&J or BMS as healthcare-sector employers is not a prestige
exception. Missing pay is neutral and there is no hard salary cutoff.

Posting identity remains conservative but order-independent. A stable ID can
survive either the aggregator-first or employer-first sighting. A URL-only
promotion retains the old URL and source, preserves manual tracker stage,
custom fields, notes, and dates, and lets scheduled Notion sync or a connected
Google Sheet converge on the canonical row. Existing sent-email records and
historical alert-issue bodies are historical evidence and are not rewritten.
Ambiguous same-label requisitions remain separate rather than being merged just
to improve the count.

The shared location gate uses `us`, `mixed`, `unknown`, and `non_us` statuses.
`unknown` is review-only and cannot alert; `non_us` is excluded from the active
board. Source-only and social/community leads remain review-only until current
employer evidence clears the role, URL, lifecycle, and location gates.

The public zero2sudo Notion feed remains enabled as a bounded review-only source.
An optional Mac OpenCLI collector starts with zero2sudo. The verified extension
and signed-in Instagram browser are connected; its probe observed 12 posts,
extracted 8 career excerpts, and found 0 actionable job URLs because available
destinations were Story/bio links. Anonymous post visibility is verified against actual caption evidence;
hourly launchd activation is still pending publication, so this
decision does not claim the collector is live. Other researched Instagram
accounts are not auto-enabled without verified US technical direct-application
links. LinkedIn remains unscraped; public search links are outbound references
only.

Private offer information must never enter public radar state: do not publish
the existence of an offer, its role, or compensation numbers in generated
snapshots, dashboards, alert issues, RSS, source records, or documentation.
Keep it in the owner-only application workflow. Resume tailoring is deliberately
out of scope for this migration. The Mac enrichment failure was traced to the
legacy Python 3.9/pip 21 environment; the fix uses a separate Python 3.12
virtual environment and modern installer, with a shared lock preserving all
unpushed manual work. Local validation is 916 passed and 3 skipped; no deployed
claim is made until CI completes and the parent release handoff is complete.


## 235. Verify the public social collector and repaired companion through actual scheduled runs (2026-11-03)

The Rules v17/v9 follow-up in PR #6644 is published as
`04f089f2aabdabe48dfdb2b4dce85ceac23bc92b`, with green branch/production CI and
a verified Vercel build. This closes the pending runtime status recorded in
DECISION #234. The hourly Zero2Sudo launch agent completed successfully and
published its first 12 observed public posts, retaining eight bounded career
excerpts. Those posts refer to Story/bio links, so they produced no invented
jobs or alerts. Public-profile counts alone never establish public access:
collection requires exact-account API proof or anonymously readable Instagram
post content matching the observed caption. Unsafe links and emails are redacted.

The existing enrichment companion failed because Python 3.9 and its old pip
could not install the current project. A separate Python 3.12 environment
preserves the old environment, honors installer overrides, and passes the
actual install step. A real enrichment cycle completed with exit 0 and
published its cached quality/scoring refresh. Both companions share one
checkout lock, preserve unpublished local commits and manual merge/rebase
work, and keep social publication limited to its own state file. Exact test,
deployment, migration, and scheduled-run evidence belongs in `docs/CLI_HANDOFF.md`.

## 236. Make Dot the preferred optional companion without duplicating cloud ownership (2026-11-04)

Victor wants Dot inside ChatGPT to support the whole project because the Mac
is not always available. Build toward capability-based companion operations:
public browser collection first, then available enrichment, owner controls,
private Resume Studio and browser application assistance. Keep GitHub Actions
and Vercel as the established crawl, state, UI, tracking and notification
owners. Dot must use the same posting identities, eligibility gates, URL
promotion, delivery receipts and lane isolation. No LinkedIn scraping.

A Dot browser connection is not proof of a persistent shell, scheduler,
private filesystem, authenticated browser or model provider. Verify those
capabilities individually and report unverified states honestly. The initial
portable doctor and opt-in launcher reuse existing companion logic. They do
not install a schedule, transfer credentials/CV files, expose Resume Studio,
or establish remote access. Dot's actual connection and cutover evidence live
in `docs/CLI_HANDOFF.md`; the phased project-wide plan lives in `ROADMAP.md`.

The current checkout lock is local and cannot arbitrate Mac versus Dot.
Begin with a controlled primary-companion cutover, preserving the working Mac
schedule until Dot's read-only capability checks pass, then stopping the
matching Mac task before enabling Dot writes. Explicit runtime configuration
is not a distributed lease. Automatic failover needs transactional ownership
and stale-writer fencing. Preserve cloud delivery ownership and notification
receipts to avoid duplicate alerts. A zero process exit does not establish
collection, model inference or publication success; actual outcomes must be
verified before claiming a feature works while the Mac is unavailable.

## 237. Show board freshness and give cloud crawls time to publish (2026-12-02)

Show the last published crawl for the selected lane on Jobs and flag delays
after six hours. Load the existing run ledger after the board to keep it out
of initial Jobs loading. The December 2 new-grad run spent about 32 minutes
crawling before publication, while the internship job repeatedly expired
after 18 minutes. Budget 60 minutes for each job and stream the logs to show
the last stage reached on cancelled runs.

The Mac's publisher guards check the common ancestor to distinguish local
changes from state published upstream during collection. Keep public post
collection on the Mac and cloud state on GitHub. The daily Stories report
can supply a verified official link for the existing owner manual-add flow
without publishing ephemeral Story content.
