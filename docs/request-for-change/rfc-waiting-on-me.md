---
title: Waiting on me -- one crew-wide list of what every Bot and chat needs from the owner, generalised from the Bots page's team inbox
status: draft
author: kiro-feature-builder
created: 2026-12-16
last-audited: 2026-12-16
audited-at: 5b9f7aa211
doc-pr: null
implementation-prs: []
tracking-issues: [54062, 52643, 20961]
supersedes: []
superseded-by: []
---

# RFC: Waiting on me

**Status:** draft. Nothing is built, and this document changes no code. It asks
a maintainer to accept or change the design, and to rule the questions in §14.

Answers [#54062](https://github.com/kirodotdev/KiroCrew/issues/54062)
(`tier:T3`, `parked`). The triage note there says the Bots page already shows,
for one team at a time, what that team's Bots are waiting on; that the sidebar
marks a chat that needs an answer; that nothing lists every Bot and chat in one
place; and that a crew-wide page fed by a new gateway-written record is a design
change. Its first slice is
[#52643](https://github.com/kirodotdev/KiroCrew/issues/52643) (the dashboard's
approval list read through the Owner approval read). The agent-declared wait is
[#20961](https://github.com/kirodotdev/KiroCrew/issues/20961) (`parked`). Its
open design is the waiting-on-you cards RFC,
[#39294](https://github.com/kirodotdev/KiroCrew/pull/39294), with its Phase 1
build in [#39616](https://github.com/kirodotdev/KiroCrew/pull/39616); this RFC
builds on them (§3.4) and does not compete with them.

**Where the code facts come from.** Every code fact was read at `origin/main`
`5b9f7aa211`. A citation names the file and a symbol in it, not a line number,
as the docs rules ask. Paths that start with `docs/`, `test/` or `website/` are
from the repository root; every other path is under `src/kiro_crew/`. What was
read and what was assumed is listed in [Not verified](#not-verified).

## 1. Summary

The owner runs several Bots and many chats. To find what is waiting on them --
an approval card, a question card, an `[OPTIONS:]` ask, a ledger item only a
person can move -- they open each Bot and chat in turn. Kiro Crew already
computes "this waits on you" in **five places**, each for its own scope, and
two of them already render an inbox:

- the Bots page's team view builds a "Needs you" inbox for **one team**
  (`website/src/pages/members/TeamView.tsx`);
- the session-dashboards page builds an attention inbox over **live sessions**
  (`website/src/pages/chat/command-center/SessionDashboardsPage.tsx`, the
  Command Center's `'fleet'` scope);
- the gateway records a **Bot's own** "waiting on you" list into its crew log
  (`dashboard/member_waiting.py` `waiting_items`, written by
  `dashboard/crewmate_feed.py` as the `waiting` fold);
- the Board derives a Waiting and a Needs-approval **lane** per session
  (`website/src/pages/chat/sessionLane.ts` `inferLane`);
- the sidebar marks a row "Needs your answer"
  (`website/src/pages/chat-sidebar/SessionRow.tsx`).

Each reads a different subset of the same live signals, and three of them run
in the browser over whatever slots the browser holds. None of them is a list
the owner can read across every Bot and chat, and none is readable without a
dashboard tab.

This RFC proposes **one gateway-side reader, one small gateway-written record,
and one list rendered at two scopes**:

- **(A) One reader.** `member_waiting.waiting_items` becomes the one reader of
  "what this chat waits on the owner for", for any listed chat rather than a
  Bot's DM thread only. It gains two item kinds beside its three: `approval`
  (from the #52643 read) and `ledger` (a work item with reason `approval` or
  `needs_human`). An agent's pinned "Action for you" ask (#39294, built in
  #39616) is a later, sixth kind, `pinned`, read from that work's store.
- **(B) One record.** The gateway writes a row-level record -- id, chat,
  kind, opened, cleared and why -- when an item opens or clears, modelled on
  `dashboard/crew_api_approval_records.py`: no question text, tool name or
  arguments on disk. It is what makes the list readable after a restart, by
  the CLI and by the Crew API, and what gives each row a stable age.
- **(C) One list, two scopes.** The Bots page's team inbox stops building its
  list from chat tails in the browser and reads (A) filtered to the team. A
  crew-wide "Waiting on me" page reads the same list unfiltered, with a count
  badge in the sidebar. The Board lane and the session-dashboards inbox count
  from the same list, so the numbers cannot disagree.

### 1.1 What changes for the owner

One page lists every open ask across every Bot and chat, newest first, one row
each: who asks, what they need, the ask type, its age, and a link that opens
the exact card or message. A row leaves when the owner answers. The Bots page's
team inbox looks the same as today but is now the same list, filtered. Status
updates and FYIs never appear. No Bot spends a model turn to build the list.

## 2. Terms

| Term | Meaning here |
|---|---|
| **chat** | A dashboard slot the owner can open: a plain chat, a Bot's DM thread, a conductor, a worker. |
| **listed chat** | A chat the owner may be shown, by the rule `dashboard/crew_api_chat_rows.py` `listed` already applies to `GET /v1/crew/chats`. |
| **waiting item** | One open ask on the owner in one chat: one of the kinds in §7.1. |
| **waiting record** | The gateway's row-level record of a waiting item's life (§7.3). It holds no ask text. |
| **ask type** | What the owner must do: `approve`, `answer`, `decide` or `do` (§7.2). |
| **scope** | Which chats a rendering of the list covers: one team (Bots page) or the whole crew (the page). |

## 3. Motivation

### 3.1 What main does today

**The Bots page team inbox.** `website/src/pages/members/TeamView.tsx` builds
`inbox` per team member. For each member it reads the chat tail
(`api.chatSlotDetail(key, CHAT_TAIL_LIMIT)`, 30 rows) and parses the newest
unanswered question with `unansweredQuestion` from
`website/src/pages/members/teamGroups.ts`. When the tail has no question but
the live frame says the turn waits on the person (`needsInput`, set in
`website/src/pages/members/useMembersPageTeams.ts` from `liveNeedsYou`, which
`website/src/pages/members/MembersPageRoster.tsx` computes with
`mateNeedsYouByKey` from `website/src/lib/crewMode.ts`; that counts
`permission` and `question` tab statuses), it adds a card with no quote that says "Waiting on your reply --
open the chat to see what it needs". `waitingNames` unions both for the status
strip's "Waiting on you · N questions". It covers one team, runs one tail read
per member in the browser, and does not show what an approval is for.

**The session-dashboards inbox.** `SessionDashboardsPage` (route
`/session-dashboards`, opened from the sidebar list menu in
`website/src/pages/chat-sidebar/SidebarHeader.tsx`) calls
`useCommandCenter(null, true, 'fleet')`. `buildCommandCenter` in
`website/src/pages/chat/command-center/model.ts` produces `attention` items of
kind `question`, `approval` and `open_session` from `api.pendingQuestions`,
`api.approvals` (`GET /api/approvals`, `dashboard/handlers/sessions_parts/live_turn.py`
`api_approvals`) and the live slots, with an "attention only" filter. It is
crew-wide over **live slots in this tab**, and it renders each session as a
dashboard card with iframes; its inbox is a side list on a page built for
something else.

**The Bot's own waiting fold.** `dashboard/member_waiting.py` `waiting_list`
reads one Bot DM thread's open asks: the newest speech row's `[OPTIONS:]` line
when unanswered, each `ask_question` card still waiting, and each pending
change card. Answering clears them by construction: a row carrying
`history.HUMAN_TURN_META_KEY`, an option note, or a pressed change card ends the
walk; an expired card is no answer. `dashboard/crewmate_feed.py` appends the
list as `dashboard/waiting_changed` (`crew_log/entry_types_surfaces.py`
`WAITING_ENTRY_TYPE`, fold `waiting`, at most `CREWMATE_WAITING_LIMIT` = 6
items) whenever it changes. It runs only for slots whose mode is
`members.DM_SLOT_MODE`, and it has **no approval kind and no ledger kind**.

**The Board lanes.** `inferLane` in `website/src/pages/chat/sessionLane.ts`
files a session under `needs_approval` (`pending_approval`, a sub-agent's
approval, a crew approval) or `waiting` (`needs_input`, a ledger item on a
person via `crewLaneSets` in `website/src/pages/chat-sidebar/board.ts`, a
stalled crew, or `has_options` once the turn ended). It is a lane per
session, not a list of asks.

**The sidebar marker.** `SessionRow.tsx` shows "Needs your answer" from the
slot's `needs_input` (`dashboard/chat_utils_completion.py` sets it from
`slot._question_pending`; `dashboard/slot_projection.py`
`kas_slot_needs_person` folds a Kiro Agent workflow hold into it) and the
subtree mark in `website/src/pages/chat-sidebar/compactTitleMarks.tsx`.

**Crew-wide reads that exist without a dashboard.** `GET /v1/crew/chats`
(`dashboard/crew_api_chat_rows.py`) serves every listed chat with a `status`
of `needs_approval`, `needs_input`, `needs_choice`, `running` or `idle`, with
no text. `GET /v1/crew/owner/approvals` (`dashboard/crew_api_approvals.py`)
lists pending approvals under `apr_` ids; their id, state, times and session
are kept on disk by `dashboard/crew_api_approval_records.py`, and the tool
name, reason and arguments are not. #52643 asks for that read to carry the
dashboard's approval row so the dashboard can read it.

**The ledger's person wait.** A worker reports `blocked` or `question` with
`reason: approval | needs_human` (`src/kiro_crew/docs/work-ledger.md`), and
the conductor relays it with `work_ask_record`. The conductor's row lands in
the Board's `waiting` lane through `crewLaneSets`; the ask itself is shown only
in that conductor's Board tab.

**What `panel_publish` carries.** `mcp_panel.py` publishes a free-form data
object into a crew's webview. It has no structured "needs you" field, so this
RFC does not read it (§6).

### 3.2 The problem

1. **No list spans the crew.** The team inbox spans one team; the
   session-dashboards inbox spans live slots in one tab; the Bot fold spans one
   Bot.
2. **Five predicates, one meaning.** "Waits on the owner" is decided by
   `member_waiting`, `teamGroups.unansweredQuestion`, `buildCommandCenter`,
   `inferLane` and `mateNeedsYouByKey`, each a little differently. The team
   strip already had to special-case "waiting, but nothing to quote" because
   its tail parser and the live frame disagree.
3. **The browser builds it.** Two of the inboxes read per-chat tails from the
   browser. Nothing outside a dashboard tab -- the CLI, the Crew API, a channel
   -- can read the list, so a Bot rebuilding it by hand spends a model turn
   each time and still cannot see an approval card (#54062).
4. **No age survives a restart.** Approvals and question cards live in memory
   (`state._pending_approvals`, `slot._approval_futures`,
   `slot._question_pending`). Only approvals have an on-disk record, and only
   through the Owner route.

### 3.3 Recorded decisions this design must keep

- [2026-09-13](../decisions/2026-09-13-options-are-read-from-the-newest-reply-only.md):
  an `[OPTIONS:]` ask is read from the newest assistant reply only; nothing
  walks back to resurrect an older one. #10173 added a backward-scanning
  "Waiting on you" card and lane and was reverted (#10615). This RFC reads
  `[OPTIONS:]` only through `member_waiting._option_items`, which already
  keeps that rule, and adds no scan. #39294 asks for a new entry that lets a
  blocked loop pin an ask instead of restating its options; this RFC needs no
  ruling on that and reads pinned asks only if that ruling lands (§3.4).
- [2026-11-02](../decisions/2026-11-02-an-ultra-mode-row-shows-only-what-needs-attention.md):
  an Ultra Mode row counts "N needs you" as approvals and questions. The count
  this RFC serves is the same set, so that row can read it unchanged.

### 3.4 Related open work: waiting-on-you cards

Neither of these is on main. Both were read at their open heads: #39294 at
`1d3274c5f2`, #39616 at `7bc741eb9e`.

- **[#39294](https://github.com/kirodotdev/KiroCrew/pull/39294)**
  (`docs/request-for-change/rfc-waiting-on-you-cards.md`, `draft`) answers
  #20961. An agent calls `waiting_on_you` (key, title, optional detail, 0-6
  options) to pin an "Action for you" card above the composer, and
  `waiting_on_you_clear` to remove it, up to 4 per session. The card is retired
  by the owner's answer or any live owner message (`meta.human`), a dismissal,
  the agent, or 7 days after its last change. It rejects #20961's end-of-turn
  `[WAITING: …]` tag, because the tag would live only as long as the newest
  reply. It keeps a conductor's ledger ask on `work_ask_record` and never pins a
  card for one, so that one ask never has two records.
- **[#39616](https://github.com/kirodotdev/KiroCrew/pull/39616)** is its
  Phase 1 build. It adds a MAC'd store, `waiting_on_you.json`
  (`dashboard/waiting_on_you.py` `WaitingStore`). Its routes are
  `POST /api/agent-waiting/set` and `/clear` (route-access `waiting_on_you.set`
  and `.clear`, `UNSTABLE`) and `.../waiting-on-you/{key}/dismiss`. It also adds
  a slot payload field, `waiting_on_you: [{key, ask_id, title, options, ts}]`
  (`dashboard/slot_projection.py`), and a `[WAITING ON YOU]` per-turn block.
  Its readers are an "Action for you · title" status on the sidebar row, the
  tab strip and grid panes, a `waiting` kind in the sidebar needs-me card
  (`website/src/pages/chat-sidebar/needsMeCard.ts`), and the Questions tab.
  `needs_input` and `mateNeedsYouByKey` are unchanged, so a pinned ask badges
  no Bot on the Bots page. The PR conflicts with main and waits on #39294's
  acceptance.
- **Scope on #39294.** A maintainer asked how cards would work for conductors
  and Bots, noting overlap with the Board and "too many cards to click". The
  author offered to limit cards to plain chats, with the tool refusing in
  conductor and Bot chats, and a reviewer asked for that narrower scope to be
  written in. #39294 still needs a ruling on amending the 2026-09-13 decision
  and a maintainer's sign-off on the design.

What this means here:

- **#39294 owns the declare side.** This RFC reserves no declare kind of its
  own for #20961. A pinned ask becomes one more source kind, `pinned`, read
  from `WaitingStore` (§7.1). This RFC adds no agent tool, no tag and no card.
- **No double count with the ledger.** #39294 keeps ledger asks off cards, so
  `ledger` and `pinned` never describe one ask.
- **Its store already gives a pinned ask its age.** A pinned ask's
  `opened_at` comes from the store's `ts`, and it survives a restart there.
  The waiting record (§7.3) needs only that ask's id and clear reason, not a
  second copy.
- **If #39294 lands for plain chats only,** every `pinned` item is in a plain
  chat. That is the "Chats" group of the page (§7.5), so the overlap with the
  Board that the maintainer raised does not reach Bot or conductor rows here.

## 4. Why this is a large change

Under CONTRIBUTING.md it is large on two counts:

- **A persisted format.** The waiting record (§7.3) is a file on users'
  machines that later code builds on; dropping it later needs a migration
  note.
- **A contract.** A new Owner read on the Crew API and a dashboard route other
  surfaces (Bots page, Board, Ultra Mode row, session dashboards) are moved
  onto.

It does not move a trust boundary: every row is something the owner can
already see in that chat (§10).

## 5. Goals

- G1. One list of open asks across every listed chat, readable with one
  request and no model turn.
- G2. One predicate: every surface that says "waits on you" reads the same
  reader, so its counts agree.
- G3. The Bots page team inbox is that list filtered to a team, with today's
  look and behaviour.
- G4. A row clears when the owner answers, by the rules `member_waiting`
  already keeps; nothing older is resurrected.
- G5. Each row opens the exact card or message.
- G6. The list survives a gateway restart as "these were open, and here is
  when they opened", without storing ask text.

## 6. Non-goals

- Answering from the row. A row links to the card; approving from the list is
  #52653 and #36933.
- A new "needs you" channel for agents. #39294 owns the declare side
  (§3.4); this RFC only reads its store as one more kind (S5).
- Reading `panel_publish` or a Bot's free-form Dashboard fields. They carry no
  structured "needs you" value, and scraping them is what #54062 asks to stop.
- Unanswered crew mail between Bots. Mail addressed to the owner can be a
  later kind; it is not a core record today.
- Notifications. The crew-companion and channel notifications keep their own
  policy (`website/src/apps/crew-companion/notificationPolicy.ts`).
- Other people's asks under Shared Crew. The list is the machine owner's.

## 7. Design

### 7.1 Item kinds

One waiting item has one `kind`. The first three exist today in
`member_waiting`; this RFC adds the rest.

| kind | Source on main | Opens when | Clears when |
|---|---|---|---|
| `options` | newest speech row's `[OPTIONS:]` line (`_option_items`) | the reply lands and its turn ends | any newer row, a human turn, an option note (existing rule) |
| `question` | `slot._question_pending`, `state._pending_questions` (`_card_items`) | the card is raised | answered or dismissed; an expired card stays until the next row (existing rule) |
| `change_card` | pending change cards (`_change_cards`) | the card is raised | pressed (`applied`, `partial`, `failed`, `cancelled`) |
| `approval` (new) | `state._pending_approvals` and `slot._approval_futures`, as the Owner approval read lists them after #52643 | the request is registered | decided, or ended (`expired`, `gateway_restart`), as `crew_api_approval_records` records it |
| `ledger` (new) | a work item whose last report has `reason: approval` or `needs_human` and a current `ask` record (`work_ask_record`) | the conductor records the ask | a new worker report, `decide` or `close` (the rule in `src/kiro_crew/docs/work-ledger.md` that releases the person-wait hold) |
| `pinned` (S5, after #39616) | an ask in `WaitingStore` (`waiting_on_you.json`), as the `waiting_on_you` slot field lists it | the agent calls `waiting_on_you` | the rules #39294 §3 sets: the owner answers or writes, dismisses it, the agent clears it, or 7 days pass |

An `options` item is listed only while its chat's turn is not running, as
`inferLane` and the Command Center already read it. A conductor's courtesy
`[OPTIONS:]` line while its crew still moves is not listed, by the same rule
`inferLane` applies (`crewBusy`, `crewOpenWork`).

### 7.2 Ask type

The type is derived from the kind, never written by an agent:

| type | kinds |
|---|---|
| `approve` | `approval`, `ledger` with `reason: approval` |
| `answer` | `question`, `options` |
| `decide` | `change_card`, `ledger` with `reason: needs_human`, `pinned` with options |
| `do` | `pinned` with no options (an action card) |

### 7.3 The waiting record

The gateway writes one record per waiting item, beside the approval records,
under the data home: `waiting_records` (exact file name and rotation chosen in
S4, following `crew_api_approval_records`). A record holds:

- `id`: `wait_` and a keyed hash of the chat's history key, the kind and the
  source's own id (card id, approval instance, work item id, row ts), so the
  same ask keeps one id across restarts and a reused caller id never collides;
- `chat`: the chat id `crew_api_chat_rows.chat_id` makes;
- `kind`, `opened_at`, `cleared_at`, `clear_reason` (`answered`, `dismissed`,
  `expired`, `superseded`, `gateway_restart`).

It holds **no** ask text, option labels, tool name or arguments. The text is
read live from the chat when the list is served. After a restart, a record
still open whose source is gone (an approval, a native card) is cleared with
`gateway_restart`, as approval records already are; one whose source is a row
in the transcript (`options`) or the ledger is re-derived and keeps its
`opened_at`. A `pinned` ask survives in its own store, so its record keeps
`opened_at` from that store's `ts`. The source id is the ask's `ask_id`, so a
re-declared ask is a new item and the old one clears `superseded`.

The record is written by the same check `crewmate_feed` runs today -- after
each growth of the chat's log, and when an approval or ledger ask changes --
widened from Bot DM threads to every listed chat. It is append-only and a
digest of the open set, so a check that changes nothing writes nothing.

An incognito or temporary chat gets no record and no row on any read that
leaves the dashboard; the dashboard's own page still lists it live while the
tab is open, as the sidebar does.

### 7.4 The crew-wide read

- **Dashboard:** `GET /api/waiting`, owner tier, classified in
  `docs/system-specs/modules/route-access.md`. It returns
  `{items, total, as_of}`; each item carries `id`, `chat` (slot key and title),
  `agent` (the Bot when the chat is a Bot thread or a session a Bot opened,
  resolved like `mateRootOf`), `kind`, `type`, `text` (redacted and clipped
  as `member_waiting._clip` does), `options` (at most
  `CREWMATE_OPTION_LIMIT`), `opened_at` and `link` (§7.6). Newest first,
  `approve` before the rest at equal age.
- **Crew API:** `GET /v1/crew/owner/waiting`, Owner scope only, through
  `crew_api_owner.owner_route`, listing the chats `listed` admits. Same rows
  without `options`. Additive; `CONTRACT_VERSION` unchanged.
- **Push:** a `waiting_changed` frame on the dashboard socket carries the new
  `total` and the changed ids, so the badge moves without polling.

The `waiting` fold in a Bot's crew log keeps its shape and limit; it becomes a
projection of this reader for that Bot's thread, so a Bot's Dashboard page
reads the same items the page lists.

### 7.5 One list, two scopes

- **Bots page, team scope.** `TeamView`'s `inbox` reads `/api/waiting` and
  keeps the items whose `agent` is in the team. `tailQueries`,
  `unansweredQuestion` and the "waiting, but nothing to quote" fallback go: an
  approval is now a row that says what it is for. The status strip's count is
  the filtered list's count. The draft-into-chat chips stay as they are.
- **Crew scope, the "Waiting on me" page.** A route (`/waiting`) renders the
  same inbox component unfiltered, grouped by Bot, with plain chats under one
  "Chats" group. A sidebar entry carries the `total` as a count badge.
- **Board.** The Waiting and Needs-approval lanes keep their per-session rule;
  the lane header links to the page filtered to that board's sessions, so the
  lane and the page are one list at two zooms, not two lists.
- **Session dashboards and Ultra Mode.** `buildCommandCenter`'s attention
  items and the Ultra Mode row's "N needs you" read the same list for their
  slots. The Command Center keeps its own in-place answering.

### 7.6 Links

A row's `link` is the route the sidebar row already opens for that chat
(`opensElsewhereOf` for a Bot thread, `/chat?sid=` otherwise) plus an anchor:
the card id, the approval's request id, or the row's message id. A ledger row
opens the conductor's Board tab at the item.

## 8. Migration plan

Each slice is one PR naming a tiered issue, independently shippable and
abandonable.

| Slice | What | Exit criteria |
|---|---|---|
| **S1 = #52643** | The Owner approval read carries the dashboard's approval row; behind `crew_api_data` the dashboard reads approvals there. | The parity test #52643 names reads both lists on one gateway and finds no difference. |
| **S2** | `member_waiting` reads any listed chat and gains `approval` and `ledger`; `GET /api/waiting`; no UI change. | A test raises one of each kind in three chats (a Bot thread, a plain chat, a conductor with a `needs_human` item) and reads six items; answering each removes it; an older `[OPTIONS:]` reply is never listed (2026-09-13). |
| **S3** | `TeamView` inbox reads S2 filtered to the team; the `/waiting` page and sidebar badge behind a Feature Preview (off by default). | The team view's existing tests pass unchanged except the removed no-quote fallback; an approval appears with its purpose; the badge count equals `total`. |
| **S4** | The waiting record on disk; `GET /v1/crew/owner/waiting`; Board lane header links to the page. | After a gateway restart an open `options` and `ledger` row keep `opened_at`; an approval row clears with `gateway_restart`; the record file holds no ask text (test greps it). |
| **S5** | `pinned` kind, read from #39616's `WaitingStore` for the chats that store covers. | Blocked on #39294's acceptance and #39616 on main. A pinned ask appears once with type `do` or `decide` and leaves when #39294's rules retire it; a conductor's ledger ask is never also a `pinned` item. |

S2 is the one that changes a shared reader. S3 and S4 are independent of each
other once S2 is on main.

## 9. Backward compatibility

- The `waiting` fold keeps its entry type, shape and limits; a Bot's
  Dashboard page reading it sees a superset only if it reads the new kinds.
  Templates that switch on `kind` get two unknown values; S2 checks the
  built-in templates under `dashboard_templates/builtin/`.
- `TeamView` loses the no-quote card. Its wording keys
  (`team_waiting_in_chat`) stay for `AttentionCard` and the command bar,
  which use them today.
- A gateway without S2 answers 404 on `/api/waiting`; the team view falls back
  to today's tail read until the preview is removed.
- No setting, default or recorded decision changes.

## 10. Security considerations

- **No new reach.** Every item is already visible to the owner in that chat
  and, for approvals, in `GET /api/approvals`. The read is owner tier on the
  dashboard and Owner scope on the Crew API; a Shared Crew teammate, an app
  token and a loopback internal caller get 403, as the approvals read does.
- **Listing rule.** The Crew API read admits only chats `listed` admits, so
  incognito, temporary, app-owned and channel-started chats, and chats another
  person created, never leave.
- **Text.** Ask text is redacted like the sidebar preview (`_redact`,
  `redact_credentials`, `redact_exfiltration_urls`) and clipped. The record on
  disk carries no text, so the file is not a new place a secret can rest.
- **Approval input.** The page shows an approval's purpose and title as
  `approvalTitle` does, not its full tool input; the full input stays on the
  card.
- **Sandbox.** The record is a crew-home leaf. Its disposition is `VISIBLE`
  only if an in-sandbox reader needs it; the S4 PR adds it to the set
  `test_sandbox_governance_mask.py` pins.

## 11. Test plan

- Unit: `member_waiting` per kind, open and clear, the newest-reply-only rule,
  a running turn hides `options`, a busy crew hides its conductor's courtesy
  line.
- Parity: the team inbox count, the Board lane membership and
  `buildCommandCenter`'s attention set all derive from one fixture through the
  new reader and agree.
- Route: owner 200, teammate and app token 403, incognito chat absent from the
  Crew API read.
- Restart: S4's exit criteria.

## 12. Real-machine verification

Per slice, on a throwaway machine: raise an approval, a question card, an
`[OPTIONS:]` ask and a `needs_human` ledger item in three chats; read the list
on the base (missing) and on the PR head (four rows); answer each and read it
empty; restart the gateway mid-way for S4.

## 13. Alternatives considered

- **A new parallel list on its own page.** Rejected: it would be a sixth
  predicate. The triage asks for one place, and the team inbox already is that
  list at team scope.
- **Widen the Bots page team view to an "All Bots" scope only.** Keeps one
  page, but leaves plain chats and conductors out, and the owner decided on a
  page of its own with a badge. The page and the team view share one
  component, so either placement is a routing change (§14 Q1).
- **Grow `/session-dashboards`' inbox.** It is already crew-wide over live
  slots, but it is a page of dashboard cards with iframes, browser-built, and
  live-slot-only. Its inbox reads the new list instead.
- **Extend the Board's "Waiting on you" lane (#17805).** Rejected by the
  owner: the lane is per board and recency-filtered, and it files sessions,
  not asks.
- **A Bot rebuilding the list hourly.** Costs a model turn per run and cannot
  see approval cards.
- **A separate `declared` kind for #20961's end-of-turn tag.** Rejected:
  #39294 rejects the tag and declares asks
  through a tool and a persisted store, so a second declare path would compete
  with it. This RFC reads that store instead (S5).
- **Fold this list into #39294's surfaces** (the needs-me card and the
  Questions tab). They are per chat, or per live slot in one tab, so they do not
  reach approvals or ledger asks in other chats. They can read this list for
  their own slot instead.
- **No record; serve live state only.** Simplest, and S2-S3 work without it.
  It loses ages across restarts and gives the CLI and Crew API nothing for a
  quiet thread. S4 is abandonable if a maintainer prefers this.

## 14. Open questions

- **Q1. Placement.** A route of its own (`/waiting`, the owner's preference)
  or a crew scope on the Bots page next to the team tabs? The component is the
  same; the answer decides the sidebar entry and the badge's home.
- **Q2. Plain chats.** Does the page list plain chats, or only Bots and the
  sessions they opened? The issue says "every Bot and chat"; the triage
  framing is Bot-centred.
- **Q3. The record.** Is a row-level record (S4) wanted, or should the list
  stay live-only until a client needs it?
- **Q4. CLI.** A `kirocrew waiting` command is LLM-facing, so under AGENTS.md
  it also ships as a read-only MCP tool. Wanted in S4, or later?
- **Q5. Change cards.** Should a pending change card count toward the badge,
  or be listed without counting? It is not a question, but it does block.
- **Q6. Feature Preview.** Which preview gates S3's page: a new one, or
  `crew_api_data`, which already gates S1?
- **Q7. Pinned asks.** Once #39294 is accepted, should S5 list pinned asks on
  this page? If #39294 is limited to plain chats, they would appear only in
  the "Chats" group. The other option is to leave them to #39616's own
  surfaces.

## Not verified

- That the gateway's slot list covers every workspace on the host. The page
  says "across all workspaces" on the assumption that one gateway's slots span
  them; S2 must confirm with a two-workspace fixture.
- That a quiet Bot thread is a live slot after a restart.
  `crewmate_feed._read_restored_threads` suggests idle threads are restored at
  start-up; `list_sessions` missing quiet threads (#54062) was observed through
  that tool's limit, not through the slot list.
- How `api.pendingQuestions` builds its list server-side; this RFC read only
  its client caller in `useCommandCenter.ts`.
- The exact Feature Preview names and the route-access tier vocabulary; both
  are chosen in the slice PRs against the specs that own them.
- The cost of running the waiting check for every listed chat rather than Bot
  threads only. It runs after log growth, not on a timer, and writes only on
  change; S2 measures it on a host with many open chats.
