# How Loops works

## Implementation plan for an interactive web explainer

**Deliverable for the next implementation session**  A static page for the researcher's personal website, with a directed graph of the Loops research workflow. The same page should open by double-clicking a self-contained HTML file. This Markdown document specifies the content, graph, visual layout, interactions, and acceptance checks for that later build.

**Reference implementation**  Loops engine 1.9.1, the newest published release present in this repository when this plan was prepared. The content describes the general engine and its default workflow. Individual workspaces can pin a different release, select different model settings, and run intake on a different schedule. The local browser and terminal dashboards are operational interfaces. This page is a public explainer with a fictional example.

## 1. What the visitor should learn

Loops turns a human research brief into a recurring workflow. A Runner decides whether to seek new ideas or attempt existing work. An Ideator proposes directions and tasks. A Computer claims a task and produces a proof attempt or computational evidence. A Coordinator handles submissions and normally requests independent judgment from a Reviewer before filing new research records. Accepted records then inform future decisions. The human researcher sets the scope, can introduce tasks and guidelines, and can resolve held work or request reports.

A visitor should be able to answer these questions after clicking through the page:

- Where do new tasks come from, and when can a Computer take one?
- What is the difference between submitting a claim, filing a reviewed result, and completing a task?
- How do failure, partial progress, duplicates, and held submissions change what happens next?
- How does a reviewed result feed back into research, and what can the researcher do with it?

## 2. Page layout and visual design

### First screen

- Use **How Loops works** as the page title. Set the subtitle to “Loops turns a research brief into proposals, checked results, and new work.” Under it place “Select a role or an arrow to see what happens there.”
- Provide four views in a compact navigation row: **Research loop**, **Review & outcomes**, **Reporting & repair**, and **Runtime**. Open **Research loop** on a fresh visit. Place **Walk through an example** beside the view controls or below them on a narrow screen.
- Give the graph most of the available width. On desktop use a graph/detail split of roughly 70/30 with a detail region at least 320 px wide. The initial detail region says “Choose a role or arrow” and shows one sentence explaining each visible line style. Selecting an item updates that region without moving the graph or changing its scale.
- Show five circles in the default view: Runner, Ideator, Computer, Coordinator, and Reviewer. Show **Open tasks** and **Reviewed records** as compact, rounded record cards. Represent the inbox in the submission arrows until the Review view is opened. Use just the role names and a few short arrow labels in the default view.
- Below the graph, include **Read the workflow as text**. Its layout follows the active view and lists its roles, arrows and their directions in reading order. Place a short engine/version note at the end of the page.

### Visual treatment

- Start with a warm off-white canvas (`#F8F7F2`), dark ink (`#18262C`), blue (`#245A73`) for flow highlights, violet (`#653E82`) for review highlights, and amber (`#865410`) for conditional paths. Use the personal site's typography if available. The standalone page can use system sans-serif for labels and a system serif for the title. Use whitespace and fine rules to separate regions.
- Give each role a circular outline and centered label. Draw the Researcher with a double ring and use the explicit accessible name “Researcher, human role.” Draw runtime and storage objects as rounded rectangles with a small, meaningful type label in their detail view. Add arrowheads to all directed paths, ending at the destination boundary.
- Use solid arrows for primary handoffs and control, dashed arrows for decisions or conditional transitions, and dotted arrows for reading, evidence, and feedback. Keep color secondary to line pattern, arrowheads, and labels. Reserve color emphasis for hover, focus, selection, and the active example step. Use a short label chip on each visibly labeled path and give unlabeled paths a full accessible name.
- Highlight the selected arrow and its two endpoints. When selecting a role or record, highlight its incident arrows and immediate neighbors. Leave other labels legible. Avoid simulated processing activity and automatic animation. Respect reduced-motion settings for any short transition.

### Desktop wireframe

```text
How Loops works
Loops turns a research brief into proposals, checked results, and new work.
Select a role or an arrow to see what happens there.

[Research loop] [Review & outcomes] [Reporting & repair] [Runtime]   [Walk through an example]

┌──────────────────────────────────────────────────────────┬───────────────────────────┐
│   (Runner) ───────► (Ideator)                             │  Choose a role or arrow   │
│      │                    ╲                              │                           │
│      │                     ╲ Submit                      │  Role purpose or handoff  │
│      ▼                      ▼                            │  What enters and leaves   │
│   (Computer) ──────► (Coordinator) ◄────► (Reviewer)     │  When it happens           │
│      ▲                    │   ╲                          │  Related roles and steps  │
│      │                    ▼    ╲ File                    │                           │
│      └────────── [Open tasks]   ▼                        │                           │
│                      [Reviewed records]                  │                           │
│   ◄······························┘                       │                           │
└──────────────────────────────────────────────────────────┴───────────────────────────┘

[Read the workflow as text]
```

The two strokes between Coordinator and Reviewer represent two individually selectable arrows. The dotted feedback path terminates at Runner. The wiring register below defines direction and behavior when the wireframe simplifies a route.

### Placement and responsive behavior

- Start the default desktop graph in a `1000 × 570` coordinate space. Use centers near Runner `(145, 105)`, Ideator `(420, 105)`, Computer `(260, 275)`, Coordinator `(665, 218)`, Reviewer `(890, 218)`, Open tasks `(615, 395)`, and Reviewed records `(360, 490)`. Start with role circles around 110–120 units across and record cards around 150 × 52. Put Reviewer request and return on separate gently curved lanes. Route filing away from the task card, the task claim into the lower edge of Computer, and feedback around the left perimeter back to Runner. Fine-tune the coordinates against arrow labels, focus rings, and touch targets.
- Give every view its own stable layout. In Review, put inbox, Coordinator, and Reviewer across the upper half, then filed records, archive, and human review in the lower half. In Reporting & repair, place Researcher and record sources left, on-request roles in the middle, and outputs right. In Runtime, put workspace selection above dispatch and storage, and put the observation tools below. Group secondary paths behind explicit workflow selectors within the view, as specified below.
- At widths below approximately 900 px, put the detail region below the graph. Use a stacked graph layout tuned for narrow screens. At widths around 360–480 px, keep the page from scrolling horizontally. If the graph needs extra width at large text settings, confine scrolling to the graph, provide a visible scroll affordance, and keep the text view available. Design controls and graph targets for roughly 44 px of usable touch area. Offer a small **Show details** link when the selected item's panel sits out of sight. Preserve the visitor's place when they close the detail panel.

## 3. Role content for the detail panel

Use the first sentence in each subsection as the opening line of that role's panel. Follow it with **Reads**, **Produces**, and **When it runs**, plus links to the relevant arrows. Add a collapsed **Implementation details** section for engine-specific file paths and settings. The prose here can be adapted directly into panel copy.

### Researcher (`researcher`)

**Sets the research question and decides when human judgment is needed.** The researcher supplies the initial brief, can submit defined tasks or guidelines, and can review or comment on held submissions. The human can work directly in the workspace, correct an item before resubmission, request a paper or report, approve individual repairs, or explicitly revise a task. Automated roles treat the initial brief as read-only. Add links to human submission, resubmission, Presenter, Writer, and Repair.

### Runner (`runner`)

**Decides whether the project needs new ideas or an attempt at existing work.** It reads the brief, reviewed record summaries, available tasks, and timing state. It dispatches an Ideator or a Computer and records why. In a direct-review loop, startup requests intake for earlier work. After a worker submits, the Runner requests review by submission ID and reads the resulting receipts. It can reuse receipts already recorded by another pass. With useful work available it continues, and with no useful work it can pause. Outstanding review, a cooldown, or a provider interruption can alter the next step. A one-cycle launch returns after dispatch and any deposit. Several Runner slots can share a workspace while each slot runs one worker cycle at a time.

### Ideator (`ideator`)

**Proposes research directions and formulates tasks a Computer can attempt.** It uses the brief, organized research records, a journal of recent ideas, and the changes since its saved record snapshot. It can propose a strategy, conjecture, insight, or task, and can return no proposals. A good task has an objective, assumptions, a completion criterion, and a plausible approach. Where useful it describes creative versus mechanical work, difficulty, and supporting evidence. The runtime deposits proposals for intake. A project-wide lock allows one active Ideator. The default five-minute cooldown is measured from the start of the last successfully completed run, including a run that returns no proposals. A failed or interrupted run allows a retry.

### Computer (`computer`)

**Claims one suitable open task and attempts a proof, calculation, or other concrete research objective.** It reads the assignment, the brief, and relevant reviewed work. It records why it chose a task or found none suitable. A runtime claim gives the worker exclusive ownership. A proof route supplies a proof or a precise record of where it stopped. A numerical route runs Python through the workspace's restricted calculation runtime with time and step limits, and records the program, outputs, and supporting run. A successful numerical report must identify a completed supporting run from that attempt. The Computer can also cite an existing reviewed result and ask the Coordinator to assess the match against the task's criteria. Main reports and separate follow-up proposals enter intake with traceable links. The task normally goes to **Awaiting review** when the main report is deposited.

### Coordinator (`coordinator`)

**Processes submitted work and controls what enters the organized research record.** It takes a per-workspace lock, finds or creates receipts, checks basic format and category, and checks for duplicates. For new evidence it normally requests independent review with the assignment, relevant records, and supporting artifacts. It can clarify or narrow a submission and request another review when supported by the evidence. It files accepted text and artifacts, updates indexes and task states, archives processed submissions, and sends unresolved items with notes to human review. Submission IDs, saved decisions, and filing plans let it resume interrupted intake. It can run from a direct-review Runner, a manual intake request, or an optional watcher. A pass explicitly configured to start a background Runner may launch one after accepting work and releasing its lock.

### Reviewer (`reviewer`)

**Independently assesses whether a submission's evidence supports its claim or objective.** The Reviewer receives the proposed record, the brief, cited evidence, artifacts where relevant, and the task's completion criterion for an attempt. It can accept, request a minor correction or clarification, identify a narrower supported claim or a partial result, or advise holding the submission. A material reframing goes back for a second judgment through the Coordinator. The Coordinator owns final filing, indexing, and task-state updates. Independent review means a separate role invocation or judgment, even when both roles use the same provider profile. A routine well-formed submission can be reviewed once. An exact unrelated duplicate can be archived without review, and a dedicated existing-result coverage assessment is a Coordinator path.

### Presenter (`presenter`)

**Produces a concise technical report about the workspace's reviewed research.** On request, it builds the four report sections in order: Insights, Major results, Conjectures, and Minor results. The brief informs the report, including conjectures taken from it. Default incremental mode reuses eligible unchanged entries. Rebuild mode redrafts them. It checks final length and compiles matching TeX and PDF files named `research-report-<project-folder>` in the workspace. Its research inputs are the brief and organized records.

### Writer (`writer`)

**Drafts one standalone research paper around an eligible, accepted Major result.** It runs when the researcher requests it and selects that result. It uses the brief, related reviewed evidence, supplied paper instructions, and a local writing skill, then saves the compiled `.tex` and `.pdf` together under `papers/`. Its public references come from sources it actually consulted. The interface should state the eligibility rule when the visitor clicks the Major-result arrow.

### Repair (`repair`)

**Audits the workspace and applies a specific, human-approved repair.** It compares task states, attempts, receipts, Markdown indexes, and intake holdings. It can propose restoring an index or previously accepted record, releasing an interrupted claim, completing a saved filing decision, or routing a held issue to an approved clarification, failure record, or follow-up task. An audit starts read-only. Each mutation requires explicit approval for that action and runs under the intake lock. Work that requires new research returns to the research queue.

## 4. Directed graph and arrow content

Every table row is one separately selectable graph edge. Put the **Caption** on the default canvas only where noted in the view instructions. Use the full caption in the detail panel and the text alternative. The arrow detail shows its source, its destination, what moves, when that transfer happens, and what it makes possible. Arrows represent logical handoffs, control, or access to saved records. For an arrow that summarizes multiple runtime operations, state the intermediary in its detail.

### Research loop

Use the five role circles and the two record cards from the wireframe. Start with visible arrow captions **Propose work**, **Attempt work**, **File results**, and **Inform next cycle**. A small **Submit** chip on each worker arrow can be shown if both chips fit without overlap. Draw Open tasks → Computer and Computer → Coordinator distinctly. The first is a claim through shared state and the second is a deposited submission.

| ID | Directed connection | Caption | Detail shown on selection |
| --- | --- | --- | --- |
| `dispatch-ideator` | Runner → Ideator | Propose work | The Runner selects ideation using the brief, project state, available work and cooldown. An active Ideator or a cooling-down project can make a Computer the next choice when suitable work exists. |
| `dispatch-computer` | Runner → Computer | Attempt work | The Runner dispatches the role. The Computer chooses and claims a suitable task through the queue and reports the selection reason. |
| `ideas-intake` | Ideator → Coordinator | Submit proposals | The runtime deposits each proposal in `incoming/` for the Coordinator's next pass. Task proposals describe an objective for future work. Other proposals may describe a strategy, conjecture, or insight. |
| `report-intake` | Computer → Coordinator | Submit evidence | The runtime deposits a task report, any numerical artifacts, and separately tracked follow-up proposals. Intake can match the report to the original assignment. |
| `review-request` | Coordinator → Reviewer | Request judgment | Sends the proposed text and supporting context for an independent assessment. A substantial change can lead to a second request. |
| `review-verdict` | Reviewer → Coordinator | Return judgment | Returns a verdict, evidence gaps, or small suggested corrections. The Coordinator uses these findings to decide what to file or hold. |
| `open-task` | Coordinator → Open tasks | Open accepted task | A reviewed task proposal is filed and indexed as Open, with an objective and completion criterion for workers. |
| `claim-task` | Open tasks → Computer | Claim one task | The Computer selects an eligible task, then the runtime claims it atomically. If a parallel worker wins the claim, the Computer can try another task. |
| `file-record` | Coordinator → Reviewed records | File results | The Coordinator writes approved records and indexes, and files supporting run artifacts where present. The reviewed result can resolve a task, record a failure, or establish bounded progress. |
| `research-feedback` | Reviewed records → Runner | Inform next cycle | The next dispatch reads the updated project state. The Ideator and Computers also draw on organized records within their own roles. A filed result informs future work even after its originating task closes. |

Use solid strokes for dispatch, submission, and filing. Use dashed for `review-verdict` and dotted for `research-feedback`.

### Review & outcomes

Provide four filters inside this view: **Intake** (default), **Completed & failed**, **Partial & covered**, and **Held & resubmitted**. Show only the relevant edges and their endpoint nodes when a filter is active. Retain the same positions across filters where nodes recur. Use the `review-request`, `review-verdict`, `open-task`, and `file-record` edge definitions above wherever they appear again.

| ID | Directed connection | Caption | Detail shown on selection |
| --- | --- | --- | --- |
| `human-submits` | Researcher → Inbox | Submit task or guideline | A researcher's task proposal goes through intake before it can become Open. A human guideline records a priority or constraint. Agent-derived interpretation belongs in Insights when supported. |
| `worker-proposes` | Ideator → Inbox | Deposit proposals | The runtime stages and deposits discrete submissions. The Ideator sees organized research inputs and can deposit new contributions. |
| `worker-reports` | Computer → Inbox | Deposit attempt report | The evidence and the assignment are linked. The worker's stated outcome is evaluated during intake. |
| `read-inbox` | Inbox → Coordinator | Process pending submissions | A stable receipt tracks a submission's review and disposition. The pass is serialized per workspace. The Coordinator prioritizes task reports that later proposals can cite. A lock, pause setting, or pending issue can delay processing. |
| `request-pass` | Runner → Coordinator | Request immediate intake | In direct-review mode, startup checks earlier work. After a worker submits, the Runner asks for outcomes by ID and waits for active intake if needed. If another pass processed those IDs, the existing receipts suffice. |
| `return-receipts` | Coordinator → Runner | Return outcomes | Outcomes tell the Runner whether it can continue from new records, use other open tasks, or must pause. A pending receipt is different from a held decision. |
| `archive-processed` | Coordinator → Archive | Archive processed source | Accepted and duplicate sources are archived after applicable filing. A duplicate can reference an existing record. An assigned task report normally still needs assessment against the task's objective. |
| `resolve-attempt` | Coordinator → Task state | Apply reviewed outcome | A reviewed success can complete the task. A first reviewed research failure generally reopens it, while a second blocks it. The failure record preserves evidence useful to later work. |
| `file-partial` | Coordinator → Reviewed records | File bounded progress | A separately reviewed, supported partial result can be filed with its precise scope. The original task remains incomplete with an explicit gap. The partial result receives its own significance assessment. |
| `link-follow-up` | Coordinator → Open tasks | Find work for the gap | The Coordinator can match an existing accepted task or independently route a new task proposal through intake. An open conjecture can preserve the question. A linked task can put the parent into Awaiting follow-up while the child remains claimable. |
| `reassess-parent` | Task state → Open tasks | Reopen for reassessment | A completed follow-up reopens the parent so its own criterion can be assessed. If the child is blocked, the parent reopens or remains blocked according to its failure count. |
| `check-coverage` | Reviewed records → Coordinator | Assess existing coverage | For a Computer's coverage request, intake checks eligibility of the cited reviewed result and assesses each task criterion. The task completes if covered. An eligible but insufficient result can reopen the task with the gap recorded and without spending the ordinary research-failure allowance. |
| `hold-item` | Coordinator → Human review | Hold with notes | Intake moves an unresolved item out of the inbox with reasons and review notes. A held report leaves its task awaiting review. Oversize evidence can also trigger a hold. |
| `inspect-hold` | Human review → Researcher | Inspect the hold | The original or preserved source and review notes show what needs clarification. An explicit reissue can identify its predecessor, and intake verifies whether the new submission supersedes it. |
| `return-to-intake` | Researcher → Inbox | Return for review | After reviewing or editing a held item, the researcher can return it to the inbox for a fresh assessment. Intake must process it again before the review outcome changes. |

Use these filter memberships:

- **Intake** — `human-submits`, `worker-proposes`, `worker-reports`, `read-inbox`, `request-pass`, `return-receipts`, `review-request`, `review-verdict`, `open-task`.
- **Completed & failed** — `read-inbox`, `review-request`, `review-verdict`, `file-record`, `resolve-attempt`, `archive-processed`.
- **Partial & covered** — `review-request`, `review-verdict`, `file-partial`, `link-follow-up`, `reassess-parent`, `check-coverage`, `resolve-attempt`. Make clear that the dedicated coverage branch can go straight from assessment to the task-state update.
- **Held & resubmitted** — `review-request`, `review-verdict`, `hold-item`, `inspect-hold`, `return-to-intake`, `read-inbox`.

In Intake, group depositors above Inbox or along the left edge, and use **Runner review requests** as an optional toggled pair of paths to avoid crowding. In Partial & covered, make `file-partial` a solid filing arrow, `check-coverage` a dotted evidence arrow, and `link-follow-up` and `reassess-parent` dashed transitions. In Held & resubmitted, use dashed for the hold and return paths and solid for renewed processing. In all filters, outgoing verdict and outcome arrows keep their own hit targets even when sharing endpoints.

### Reporting & repair

Use two subviews, **Research outputs** and **Repair**, with Research outputs selected when this view opens. Give the on-request roles their own circles and show the request from the researcher at the start of each path.

| ID | Directed connection | Caption | Detail shown on selection |
| --- | --- | --- | --- |
| `request-presenter` | Researcher → Presenter | Request report | The researcher requests a report on the current reviewed project state. |
| `presenter-evidence` | Reviewed records → Presenter | Read reviewed material | The brief and indexed material provide the report's four sections. Incremental mode checks content and relevant evidence versions. |
| `presenter-output` | Presenter → Research report | Compile report | Saves a project-wide TeX and PDF pair at the workspace root. |
| `request-writer` | Researcher → Writer | Request paper | The researcher selects an eligible Major result and supplies instructions for one paper. |
| `writer-evidence` | Reviewed records → Writer | Use selected Major result | The selected result anchors the article. Its evidence and related records define what the paper can support. |
| `writer-output` | Writer → Paper files | Compile manuscript | Saves a TeX and PDF pair in a paper directory. |
| `request-audit` | Researcher → Repair | Request audit | Explicitly starts a read-only comparison of project records and operational state. |
| `repair-evidence` | Workspace state → Repair | Compare records and state | Cross-checks task and attempt state, receipts, indexes, inbox and review queue within the requested audit. |
| `repair-findings` | Repair → Researcher | Return proposed repairs | The researcher receives findings and specific action proposals. |
| `approve-repair` | Researcher → Repair | Approve one repair | Approval identifies one action and any content it may file. |
| `apply-repair` | Repair → Workspace state | Apply approved action | Rechecks applicability, takes the Coordinator lock, makes the specified change, and records its attribution. |

Use dotted strokes for evidence inputs, and dashed for the findings and approval paths. Use separate routes for `request-audit` and `approve-repair`. For Repair, place the findings and approval arrows on opposite sides of the researcher-to-repair lane so each remains independently clickable.

### Runtime

Use two subviews, **Workspace & execution** and **State & recovery**. Show the researcher's brief as a distinct input in the former. Present the runtime as the software that enforces workflow transitions and permissions while the model-backed roles make research judgments.

| ID | Directed connection | Caption | Detail shown on selection |
| --- | --- | --- | --- |
| `choose-workspace` | Researcher → Launcher | Select workspace | The launcher chooses the workspace by ID or by the current managed workspace and loads its pinned, verified engine release. Each workspace has its own brief, settings, research files, and runtime state. |
| `supply-brief` | Research brief → Runner | Set research direction | The researcher supplies `initial/`. Automated roles read it within the selected workspace. The brief defines which questions matter and what counts as a major advance. |
| `launch-workflow` | Launcher → Runner | Start a Runner slot | A loop can run in a terminal or be started from a dashboard. Several loops may share one workspace with serialized claims and intake. |
| `choose-profile` | Provider profile → Runner | Select workflow provider | Engine 1.9 uses one provider profile per workflow. Model and effort can vary by role. Explicit launch profile and caller information can select the provider, with a project fallback. The Runner snapshots role settings at startup. |
| `request-calculation` | Computer → Calculation runtime | Run a calculation | The runtime validates the request and runs local Python in restricted scratch space with configured limits. A proof route can proceed without a calculation. |
| `return-calculation` | Calculation runtime → Computer | Return run evidence | Returns exit status and output, stores the program and log, and can checkpoint completed steps in live mode. A completed calculation supplies inspectable evidence for a claim. |
| `log-literature` | Managed model calls → Literature log | Record prior-work checks | Role calls record searches, including unsuccessful queries, consulted pages, and recalled but unchecked leads. The log distinguishes consulted evidence from an unverified lead and preserves provider traces when available. |
| `save-claim` | Computer → Workspace state | Save claim and attempt | SQLite coordinates task ownership, attempts, and recovery. The task record and index reflect the task's state. An interrupted worker can release the claim without spending the ordinary research-failure allowance. |
| `save-receipt` | Coordinator → Workspace state | Save review and filing progress | Submission IDs and receipts connect review to filing and allow recovery. Matching saved judgments can be restored. An input change can trigger reassessment. |
| `restore-state` | Workspace state → Coordinator | Resume pending intake | Pending work can resume from saved decisions and filing plans. A completed receipt lets the runtime report a prior outcome instead of re-filing the contribution. |
| `publish-activity` | Workspace state → Activity log | Trace workflow events | `ACTIVITY.md` projects saved events with UTC timestamps, roles, run IDs and workflow IDs. Attempt and submission IDs connect later intake. Provider, model, and usage appear when known. |
| `observe-run` | Workspace state → Local dashboard | Observe active work | The actual Loops dashboard shows live activity and offers controls to the researcher. It reads workspace status and can start or stop local Runner processes. |

For **Workspace & execution**, show `choose-workspace`, `supply-brief`, `launch-workflow`, `choose-profile`, `dispatch-computer`, `request-calculation`, and `return-calculation`. For **State & recovery**, show `save-claim`, `save-receipt`, `restore-state`, `publish-activity`, `log-literature`, and `observe-run`. Use dashed for settings and recovery and dotted for observed state. In the latter view, group the activity and literature logs in the same visual area with distinct cards and distinct endpoints.

## 5. System detail for the expanded panels

### Records and state

| Object | Panel explanation |
| --- | --- |
| Research brief | `initial/` contains the human-authored starting question and constraints. The researcher can revise it in a manual session. |
| Inbox | `incoming/` is the handoff point between deposited work and accepted records. The Coordinator and Reviewer can consult pending work within their scope. The researcher and explicitly requested Repair have access as appropriate. The Ideator and Computers deposit through the runtime. Runner and Presenter use organized research records. |
| Open tasks and task state | `tasks/index.md` shows assignable work and current statuses. The runtime keeps claims and attempts in SQLite. An eligible task flows from **Open** to **In progress** to **Awaiting review**. Reviewed outcomes can produce **Completed**, **Open**, **Blocked**, or **Awaiting follow-up**. Completed task records are kept in `tasks/archive/`. |
| Reviewed records | Markdown records and indexes retain evidence, citations, and attribution. A result can contain a proof, computation, or reviewed failed attempt. Results link to numerical runs in `numerics/` where appropriate. Files can be read independently of an agent session. |
| Archive and human review | `archive/incoming/` holds processed sources. `review-queue/` holds unresolved items and review notes. When a submission is corrected before filing, the original is backed up as appropriate. A confirmed replacement may archive a superseded proposal while linking its review history. |
| Workspace state | `.runtime/state.sqlite3` coordinates attempts, cooldowns, receipts, and activity. Scoped request files and calculation checkpoints preserve model handoffs and outputs. A fresh experiment copy can start from the brief and intentionally selected research files with fresh operational state. |

Show a compact glossary in the Reviewed records panel:

- **Major result** — a central, independently supported advance on a specific main question in the brief, with its scope, significance, and remaining gap recorded.
- **Minor result** — a supported finding with local significance, such as a lemma, restricted case, or method check.
- **Failed result** — a meaningful, reviewed account of what was attempted and where it stopped.
- **Conjecture** — a precisely stated open claim. A proof or disproof belongs in a result.
- **Strategy** — an approach to a research question. **Task** — a specific objective with a completion criterion.
- **Insight** — an interpretation grounded in reviewed evidence. **Guideline** — a priority or constraint supplied by the researcher.
- **Numerical run** — the program, outputs, and run metadata that a result can cite as evidence.

### Operational cases visitors can expand

- **Scheduling** — Direct-review loops request intake at startup and after deposits. An independent manual pass or optional watcher shares the same project lock. The watcher defaults to five-minute checks. `--run-runner` is opt-in and launches one background Runner dispatch after a pass accepts work and releases the lock. A regular `runner run` is also one dispatch, whereas `runner loop` provides recurring direct-review cycles.
- **Pause and stop** — A normal stop-after-task lets the worker finish and the loop handle its review before exit. A compute-only stop saves the submission for later and can leave review pending. A project intake pause prevents new reviews after the current submission while Computers may still submit. Resuming intake enables a future pass.
- **Interruptions and recovery** — Interrupted claims can reopen while preserving the attempt history. Provider-limit recovery in a running loop may wait for a reset, recheck intake and retry the interrupted task if it is still open. Persistent receipts let another pass finish work already planned. Live Computer sessions keep completed calculation checkpoints within the current attempt where supported. Keeping recovery cases distinct helps explain why an interruption does not count as a second research failure.
- **Independent review** — Coordinator follow-ups may resume a provider conversation scoped to one submission and reuse matching saved judgments. The Reviewer makes a separate judgment with its own attribution. The runtime can reopen a missing Coordinator conversation with the saved evidence, and also supports fresh-call operation. File-based requests and structured replies carry evidence and decisions between local code and model calls.
- **Research boundaries** — The selected project determines the files available to managed roles. The planned website uses static explanatory content and the fictional example below. Live dashboards provide project controls in their existing environment.

## 6. Guided example

Label this **Illustrative example** wherever it appears. Use a mathematical example simple enough to read without domain knowledge. The fictional brief asks several questions about patterns in finite sums. The task is “Prove that the sum of the first *n* positive odd numbers is *n²* for every positive integer *n*.”

| Step | Highlighted elements | Text for the guide |
| --- | --- | --- |
| 1. Set the direction | `researcher`, `brief` | The researcher writes the brief. It gives the project a direction and is available to automated roles as a read-only input. |
| 2. Turn an idea into a task | `dispatch-ideator`, `ideas-intake`, `open-task` | The Runner chooses the Ideator. The Ideator proposes a proof task and defines its completion criterion for all positive integers. Intake accepts it as Open after review. |
| 3. Claim the task and build evidence | `dispatch-computer`, `claim-task`, `report-intake` | A Computer claims the task. It uses `(k² − (k − 1)²) = 2k − 1` for `k = 1, …, n`. Summing the successive square differences leaves `n²`. It submits the argument and the exact claim. The task is Awaiting review. |
| 4. Check the scope | `review-request`, `review-verdict` | The Reviewer checks that every intermediate square cancels and that the argument covers all positive integers. Independent review supplies the verdict to the Coordinator. |
| 5. File and continue | `file-record`, `resolve-attempt`, `research-feedback` | The Coordinator files this illustrative supporting result as Minor and marks the task Completed. A later cycle can use the proof technique or take a different Open task. |

After step 4, offer **What if only examples were checked?** as a branch. Suppose the worker checked the identity through `n = 10` with reproducible output. Review can recognize the finite check when it adds evidence, and the original all-*n* objective remains incomplete. An accepted follow-up can target the missing proof. If the evidence is insufficient even for a bounded finding, show a hold or a reviewed failure depending on what the report supports. Use explicit alternative cards in the guide so the example remains deterministic. A short counterfactual note can also explain that an existing reviewed proof may resolve the assignment through criterion-by-criterion coverage.

## 7. Interaction and implementation contract

### Interaction

- A node or arrow is selectable by click, tap, and keyboard. Pointer movement can preview an item and reveal its short label. Selection persists until the visitor clears it or chooses another item. Opening details never depends on hover.
- Give the graph a logical tab order. Use one focusable control per visible node or arrow and make tab labels such as “Computer” and “Computer to Coordinator, submit evidence” explicit. Enter and Space activate the focused item. Escape clears a selected item or closes an active help surface. Then focus returns to its initiating control when that control is visible.
- A node panel shows its purpose, reads, produces, trigger, and links to visible incoming and outgoing arrows. For role links in another view, switch to the relevant view and select the target in one action. An arrow panel leads with direction and short action, followed by what moves, preconditions, consequence, and links to its endpoints.
- The selected graph element keeps focus after activation. Announce a short selection change to assistive technology and provide a focusable detail heading for visitors who want to move directly to the panel. On narrow screens, use an inline detail region that follows the graph in reading order and avoid a modal focus trap.
- Store view and selection in a version-stable URL fragment, for example `#review/intake/edge/review-request` or `#loop/role/computer`. Explicit navigations should work with browser Back and Forward. Hover and focus previews leave the URL alone. Validate fragments and fall back to the default view if a route is unavailable. Cards use a `record` route segment and role circles use `role`.
- The guide uses deliberate **Back**, **Next**, **Show the alternative**, and **Exit example** controls. Each step opens the appropriate view or filter and can show linked handoffs from a second view in its step text. Exiting restores the visitor's pre-guide view and selection. Leave the guide off by default.
- The text view presents the same named graph relationships, in order, and offers the same explanations and cross-links. Include a short static summary and the main flow in the shipped page so a reader can learn the essentials when scripting is unavailable. Print the static summary and expanded explanatory text in natural reading order.

### Implementation sequence for the next Codex session

1. Transcribe the role entries, record cards, edge tables, and guide into one maintained content model. Give nodes stable IDs and a type of `role`, `human`, `record`, or `system`. Suggested IDs for cards and systems are `brief`, `open-tasks`, `reviewed-records`, `inbox`, `archive`, `human-review`, `task-state`, `workspace-state`, `report`, `paper-files`, `launcher`, `provider-profile`, `calculation-runtime`, `model-calls`, `literature-log`, `activity-log`, and `local-dashboard`. Each edge stores its ID, endpoint IDs, caption, line style and panel text. Views define their member IDs, coordinates, label placements, routed edges and text order. Guide steps reference those IDs rather than copying the graph content.
2. Build the first graph from this model. Use inline SVG for paths, arrowheads and circular outlines where appropriate. Use HTML buttons positioned over the graph or an equivalently accessible implementation for selections. Give a narrow visible path a generous transparent pointer hit stroke and a separately focusable label control per edge. When two arrows run side by side, use distinct hit areas and labels as additional targets. Ensure purely visual SVG components do not duplicate the button announcements.
3. Implement the detail panel, view filters and fragment routing. Verify that every ID resolves, every active edge's endpoints are present, filter controls can be navigated from the keyboard, and keyboard focus follows all cross-links predictably. Use the same content model for the text view.
4. Add the guided example and the alternative branch after the base graph is usable. Check arrow directions and task statuses against the named runtime sources below. Use only the synthetic example in the public build. Keep personal contact information, real research files, private run IDs and workspace logs out of the site assets.
5. Package one standalone page, suggested filename `loops-workflow.html`, with its graph data, styles and script included. Use standard browser features without a framework or network dependency for the standalone copy. The researcher should be able to double-click it and get the same experience as on the hosted copy. On the personal site, place it on a route such as `/research/loops/` and adapt the surrounding navigation and typography to the host. If host policy requires separate scripts or styles, serve the same content with same-origin assets and keep the standalone copy available for local use.

### Acceptance checks for the later build

- **First impression** — A fresh visit shows one graph with five role circles, two clearly different record cards, and no open detailed description. A viewer can follow the submit–review–file–feedback loop from the arrows.
- **Selectable paths** — Every visible circle and arrow opens the correct detail. Both review arrows and the two directions of Repair communication work independently by pointer and keyboard. Text and arrowheads agree on the source and destination.
- **Workflow accuracy** — Task proposals can become Open, Computer reports await review, accepted successes can close tasks, held reports remain unresolved, and a partial result leaves the original objective incomplete. The ordinary retry limit and interruption exception are discoverable. Presenter, Writer and Repair are explicitly human-triggered.
- **Navigation** — Shared fragment links open the expected item at desktop and mobile sizes. Invalid fragments fall back gracefully. Back and Forward and exiting the guide restore the expected view. Hover changes no persistent state.
- **Accessible reading** — Test keyboard-only operation and at least one screen reader. Check focus order, close and return behavior, contrast, readable short labels, and the text alternative. Test reduced motion, 200% zoom, and touch targets at 360 px and 390 px widths.
- **Local and hosted use** — Open the standalone page directly in Safari, Firefox and Chromium with networking disabled. Verify the default graph, selection, text view, and guide. Test a hosted preview under its final subpath for navigation and asset behavior. Check for private project data and third-party requests.

## 8. Repository sources for the implementer

- [Project role and workflow design](PROJECT_NOTES.md) and [role prompts](prompts/) describe responsibilities and expected records.
- [Runner instructions](RUNNER.md) and [role dispatch implementations](research_runtime/roles.py) describe startup, cooldown, selection, proof and calculation attempts, review handoff, and retry behavior.
- [Coordinator entry point](coordinator.py), [intake implementation](research_runtime/intake.py), and [intake decision checkpoints](research_runtime/intake_session.py) define trigger modes, receipts, review branches, filing, and recovery.
- [Task state transitions](research_runtime/tasks.py) and [record category definitions](prompts/record-categories.md) define eligibility, claims, outcomes, partial work, and significance.
- [Computer session runtime](research_runtime/computer_session.py), [calculation runner](research_runtime/compute.py), and [literature logging](research_runtime/literature.py) describe evidence, checkpoints, and search records.
- [Launcher and release selection](loops.py), [workspace defaults](project-template/research.toml), and [1.9.1 release manifest](.engines/1.9.1/.loops-release.json) establish the described release and configuration.
- [Presenter](research_runtime/presenter.py), [Writer](research_runtime/writer.py), and [Repair](REPAIR.md) establish the on-request paths and artifact behavior.
- [Project documentation and command reference](README.md) explains intake controls, profile selection, dashboards, usage, and activity. [Workflow tests](tests/test_workflow.py) show executable examples of intake and task-state behavior.
