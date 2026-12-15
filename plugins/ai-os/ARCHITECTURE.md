# The AI-OS job framework

The skills in this repo describe *what* to do to a maintained folder (onboard a wiki, ingest an
item, reconcile the wiki). This document describes the *shape of the system around them* — how a
headless assisting system is built over a person's real folders so it stays robust, cheap, and
reproducible. The knowledge wiki is the first job family this repo ships, not the boundary of the
design.

It is deliberately generic. A concrete deployment (an unattended pipeline on an always-on machine, a
cron job, a Cowork session a person drives by hand) supplies the timer, the storage, and the model
runner; this framework is the design those deployments share. The reference deployment is
[`family-ai-os`](https://github.com/boshuthebuilder/family-ai-os), which consumes this repo as a
pinned dependency.

## The unit of work: a job

A maintained folder runs **jobs**. A job is one pass over the folder: it reads folder state, reasons,
and returns a structured result that deterministic guards turn into changes. The reasoning is usually a
**single model call** (`single_shot`); a job may instead run a **bounded, read-only agentic loop** that
investigates before it answers — but it returns the *same* structured contract, is given *read-only*
tools only, and every write still flows through the deterministic guards (a write tool inside the loop
would bypass them and is not allowed). One call or a bounded loop, the reasoning stage is the only
non-deterministic part; the execution mode is a per-job config choice, not a different contract. Updating the wiki
is the most common thing a job does — but it is one job family, not the definition. A job can
equally propose a folder re-organisation, clean duplicates, suggest structure improvements, or
improve the wiki's own Schema. Each such family is its own **archetype** with its own write
contract, flowing through the same three layers and the same gate described below.

What a job family may *touch* is part of its archetype's contract. File-ingest reads the owner's
files in place and writes only the wiki (plus filing inbox items under existing top-level folders); a
folder-hygiene archetype would *propose* moves and deletions for the owner to approve, not execute
them. Whatever the family: every write goes through the deployment's deterministic guards, and
anything that touches the owner's own material defaults to propose-only.

One writer that is not a job also touches the owner's folders: the deployment's **capture surface**
for owner testimony. When the owner states a fact about a matter whose documents sit in the folder, it
writes an **owner confirmation record** beside those documents: the owner's words verbatim, dated and
attributed (`wiki-maintenance`, *The shape of a folder*). It is an operator entry point, run on the
owner's explicit statement, and it holds the only grant to write a record. No model job holds that
grant. The deployment's guards refuse any job write, filing, move, rename or sweep that would create,
alter or remove a record, so the record stays a source rather than something a job can launder output
into.

The first archetype this repo ships is **file-ingest** (see
`plugins/ai-os/skills/project-onboarding/archetypes/file-ingest/`), whose two standard jobs are:

- **`ingest`** — incremental and **reactive**. Drain the inbox, update the pages each new or changed
  source touches, append to the log. Cheap; runs often.
- **`reconcile`** — comprehensive and **periodic**. Reconcile the whole wiki against the files
  (dedupe, sweep orphans, fix stale claims, confirm the structure holds). Expensive; runs on a clock.

The second is **user-synthesis** (`plugins/ai-os/skills/project-onboarding/archetypes/user-synthesis/`): a gated
synthesis of a per-person, cross-project view (see *Tiers and identities*, below). It also shows that
an archetype's *source* need not be the owner's files at all — its sources are other wikis, and the
owner confirmation records in those wikis' project folders. Whatever
the source, the same shape holds: gather presents the model a deterministic, access-scoped view of
it, and only the reasoning step is a model call. Its user-tier vault is **incrementally evolved**, not
regenerated, so — like file-ingest — it is a **pair**: an incremental, reactive `synthesise` and a
periodic `reconcile` twin (see *The type-1 user vault*, below, and the twin rule under *Scheduling*).

The third is **code** (`plugins/ai-os/skills/project-onboarding/archetypes/code/`): a periodic `digest` + a
`code-review` over a **git clone** the system reads read-only — a third kind of source (a repository,
not the owner's documents or other wikis). It reaffirms the boundary: gather reads the clone's history
*deterministically* (`git` is a pure function of clone state), the reasoning summarises or reviews, and
the only writes are report pages through the deployment's guards — never to the code. A code project
offers no `ingest`, since its source is a clone, not an inbox of documents.

The fourth is **folder-curation** (`plugins/ai-os/skills/project-onboarding/archetypes/folder-curation/`):
a deterministic periodic `audit` (a hashing walk under the shared scan contract, rendered to an audit
pair; no model call at all) and a propose-only `curate` (one model call over the audit, returning a
move-plan the owner approves row by row). It is the folder-hygiene family this document anticipated,
and it fixes the contract in two places the others do not reach: a job may sit *entirely* below the
determinism boundary and still be a job (scheduled, counted, fail-loud), and a job may touch the
owner's own material only by **proposing** rows that a separate, owner-triggered execution applies
under guards. Curation precedes onboarding, as the first part of preparing a folder (see *Preparing a
folder before onboarding*, below); the `folder-curation` skill is the method.

The names are the same as the modes: a job's `id` equals its `mode`, so there is no third vocabulary.

## The three layers of a job

A job is **not** a monolith. It is three layers, each with a single home, composed at run time:

1. **The prompt template** — the per-job *procedure*. It knows this job's specifics: where the inbox
   is, how to name a filed document, what to check, and the exact structured output to return. It
   **references the skill** for the conventions rather than restating them. (`ingest.md`,
   `reconcile.md` in the archetype.)
2. **The skill** — the shared *conventions*. `wiki-maintenance` is the single home for *how* a wiki
   is kept: the page model, provenance, the never-overwrite-a-human-edit rule, surfacing. One home,
   reused by every job and every interactive session.
3. **The deterministic guards** — the *enforcement*, in the deployment's code, not the prompt. The
   inbox path, the "file only under an existing top-level folder" rule (and, where the deployment creates
   folders below one, the bounds it creates them within), the `.proposed.md` write-guard, the in-root path
   check: these are enforced deterministically so the model **cannot** violate them even
   if it tries. The prompt *describes* the intent; the code *guarantees* it.

The split matters: guidance the model reads (layers 1–2) is prose it can be persuaded against;
guarantees (layer 3) are code it cannot. Put a rule in the layer that can actually hold it.

**A reviewer is never the author, and code holds that.** The rule is
[the core wiki rule's acceptance](skills/wiki-maintenance/SKILL.md#acceptance); the design point is
where it lives. A prompt can ask for a different reviewer but cannot notice it was given the same
one, so the rule belongs in the code that records a verdict (a preparation tool in an interactive
session, the deployment's guard for a job), never in the prompt alone.

## The determinism boundary

> Everything except the reasoning step is a deterministic function of folder state, config, files,
> and the clock. Put non-determinism **only** in the reasoning step.

Gathering what changed, hashing files, reading a snapshot, filing under an existing folder, rolling
frontmatter dates into a Deadlines page, **rendering a calendar snapshot into a `Coming Events` view**,
writing the audit log — all deterministic. A calendar feed is an external read, not file-derived, and
its forward view is a pure function of the snapshot; rebuilding it through the model each run is both
waste and a source of churn, so it is rolled up deterministically exactly like Deadlines and the
prompt templates are told not to build it. Only the *understanding* (what does this document mean,
which page does it touch, what should the summary say) is a model call. This is what makes the system testable, reproducible, and cheap: the same folder
state yields the same gather and the same writes; only one stage is a fresh sample from a model. A
**class policy** is part of the gather contract: which files are hashed in full, which are counted
only, which are never presented to a model; without it a library of photographs or imaging costs a
full walk every tick, or is silently skipped, which is worse.

**A reasoning step split across chunks is still one step, and the join is deterministic.** When a
batch is too large for one call, the answers come back in pieces and something has to put them
together — and that join is where a nondeterministic stage does its quietest damage. An answer
*missing* is visible and retryable; an answer attached to the **wrong item** is a confident, correctly
formatted, wrong result that no downstream step can detect. Near-identical inputs are where it
happens: a run of monthly statements, a folder of timestamped scans, a set of images named by
convention. Two rules make the join safe, and both belong to the deterministic side:

- **Answers are matched by an identifier the engine issued**, never by position in the reply and
  never by echoing back a path or a name — those are precisely the values a model normalises,
  truncates or collapses when two inputs look alike.
- **The returned set is reconciled against the requested set before anything is applied**: exact set
  equality, a duplicate id rejected, an unknown id rejected. A chunk that fails reconciliation is
  **retried halved, never applied in part** — halving separates the look-alikes that caused the
  collapse — down to a chunk of one, where the failure is a single unanswered item and the ordinary
  retry path takes it. Applying the matched subset of a failed chunk is the tempting wrong move: it
  banks exactly the answers whose neighbours were mishandled.

**A job's reasoning stages may have different capability needs, and routing is declared per stage.**
Model routing (`compatible_models` and its budget siblings) is written per *job* because most jobs
reason once. A job that reasons more than once — a per-item pass over a batch and then one pass over
the whole batch's results — has two different requirements: the per-item stage is small-context, high
volume and belongs on the cheapest backend that clears the bar, while the whole-batch stage sees
everything at once and is the one that needs the strongest reasoning. A deployment that can only
route per job resolves the whole job at the stronger tier and pays the per-item volume at that price;
say which stage needs what, so the choice is visible rather than accidental.

## Durable extracts for rendered wikis (opt-in)

A deployment may adopt **deterministic rendering**
([`wiki-maintenance`'s optional profile](skills/wiki-maintenance/SKILL.md#deterministic-rendering-optional-profile))
for a document wiki. This is an additional profile, not a replacement for body-based wikis or
incrementally evolved user-tier Knowledge. Every page already has a contract under the core wiki rule;
the profile changes only how the pages it names are produced. The Schema declares which pages use it.
For those pages, durable structured extracts, dated owner
assertions, the page-type contract and the clock are the renderer's inputs; page prose is an output,
never the editable source of a figure. The deployment owns the renderer and its write guards.

Store validated answers in the audit tier with source content hashes, extraction purpose and schema /
prompt version, the producing model and tier, and validation status. A source hash alone cannot
invalidate an extraction made under an obsolete question or schema. Understanding, identifiers,
dated figures and page answers are useful extract kinds, not a mandatory four-file layout. Resolve
answers by engine-issued source ids. A restarted worker merges only complete, validated answers with
the same cache identity; retain the first such answer, report conflicting answers, and replace it only
through an explicit versioned reread. This does not relax the whole-chunk reconciliation rule above.

An incremental ingest replaces changed extracts and renders affected pages. A full regeneration
renders the complete validated set; neither operation may discard owner assertions or manual pages.
A deterministic rebuild needs no second model pass just to repeat its render, but still needs source,
contract, link, stale-page and privacy verification. The existing ingest/reconcile pair remains valid.

**Use the consumer's gaps to choose the next reasoning pass.** Join unresolved fields or identifier
suffixes to per-source names, references and summaries; reread the matching sources with explicit
per-item hints. Record the attempted hint and remaining gap. A hint is a search instruction, never
evidence that the missing fact exists; do not invent a completion to make the counter reach zero.

## The gate before the model

The single most important cost-and-robustness property:

> A deterministic change-detector decides whether there is anything worth a model call **before** one
> is made. When folder state hasn't moved, the job does nothing — no model call, no spend.

So "reactive" does **not** require a fragile file-watcher. It means **running the cheap deterministic
gate often** — on a short interval, or woken by an event — and letting the gate fall through to a
no-op almost every time. A burst of changes between two ticks coalesces into one run. The expensive
reasoning step is reached only when the gate finds new or changed inputs.

What the gate counts as "something changed", for the file-ingest archetype:

- an item is in the inbox;
- a source file is new, or its content hash differs from the last time it was ingested;
- the calendar feed's event set has changed since the last successfully-ingested snapshot
  (hash the events, ignoring churn like a regenerated-at timestamp).

For the user-synthesis archetype, the same rule over different inputs: the content of every wiki the
identity may access, the owner confirmation records in those projects' folders (so a record reaches the
vault once a run shows it, before the project's own ingest has folded it in), plus the accessible-project
set itself. The more expensive the reasoning step,
the more the gate matters — a full cross-project synthesis is the costliest pass in the system, and
the gate is what makes running its check every few minutes free.

A change is only **consumed** (recorded as seen) once the run has actually absorbed it — i.e. on a
successful write, not merely on observing it. A failed or skipped run leaves the change pending, so
the next gate re-detects it. This is the fail-loud rule applied to the gate itself. For a user vault
the owner confirmation records are consumed **per record**, each only when the run showed its full
text: a record omitted for budget, truncated, unreadable or blocked stays pending, or blocked, and
never counts as absorbed, however the run's other inputs fared; one aggregate hash over every input
would mark an unshown record seen. The mechanics, the retry of a failing read without opening the
gate and the blocked state, are the archetype's
[`scheduler.md`](skills/project-onboarding/archetypes/user-synthesis/scheduler.md).

### Sending a reactive run only what changed (optional capability)

The gate decides **whether** a run happens. It does not decide **what the run is sent**, and a run that is
sent every input each time grows with the folder: its cost follows the size of the whole, not the size of the
change, and once the whole passes the budget every run is cut. A deployment may therefore scope a reactive
run's inputs to the change. The rules, each of which the deployment's code holds:

- **Keep a record of what was shown, per input.** One aggregate hash says that something moved, not what. The
  record holds a token for each input a committed run showed a model.
- **Write the record only after a successful write, and only with what the run showed.** An input the budget
  left out, or that could not be read, stays out of the record, so a later run sends it. Never fill the record
  from the gate's hash: that hash was consumed by runs that showed part of the inputs.
- **Send what differs, and send a changed input before one the record has never held**, across every source
  and not only inside each one, so a correction does not wait behind a backlog.
- **Send the existing pages the change touches, and refuse a write to a page that was not sent.** A model
  that cannot see a page cannot merge into it; the write guard is what turns "not shown" into "not changed".
  Name the pages that were not sent, so the model does not read a short list as a small vault.
- **An input has gone only on positive proof.** A source that could not be walked this run, or that is not
  among this run's sources, proves nothing; a listing that came back empty proves nothing. Only the file
  system saying the file is not there does.
- **The record belongs to the output it was written for.** When the output moves, every input is sent again.
- **The periodic twin is still sent the whole.** It is what finds a claim that rests on an input that did not
  change.

A deployment without this sends every input, as before.

## Fail loud, never silent

A blocked, denied, stale, or missing read is a **named state**, never a benign empty default. An
empty inbox, a denied calendar grant, and a stale snapshot are three different things and must look
different. A read that can fail returns a status (`ok | empty | stale | missing | error`), and only
`ok` participates in the gate — a stale snapshot must never masquerade as "nothing changed" and
suppress a real change, nor blank a page it can no longer see.

The same principle governs any **capped or truncated view** the gather stage hands to a model. A
listing that was trimmed to fit a context budget is a *partial view*, and it must be **marked as such**
in the context — a sentinel `omitted: N` **count** on a capped section (and, where the deployment can,
the `omitted_paths` themselves, kept distinct from the count), a `truncated` flag when a listing didn't
fit at all, an `excerpt_truncated` marker on a page shown only in part, and a *distinct* list of
sources known to be deleted/moved (as opposed to merely not-shown). This is a gather-contract
requirement, not prompt etiquette: without it a prompt cannot tell "this page is gone" from "this page
wasn't shown this run", and the review found that ambiguity is what makes a model report false
orphans, false missing-pages, and rewrite pages whose unseen tail it then drops. Mark the partiality
deterministically at the boundary; the prompt templates are written to trust those markers.

### Backend answers that are not answers (optional capability)

Deployments adopting degenerate-answer detection use the following contract; existing retry policies
remain valid until this capability is enabled.

An empty final answer, an explicit zero-output-token final result, or a known continuation/echo
placeholder is a named **degenerate** backend outcome. Stop retrying that backend for this run; record
the evidence and route outstanding items to another eligible backend or leave them pending. Missing
usage metadata is not a zero-token result, and intermediate tool turns are not final answers. A valid
empty structured result may mean no work; validate it against the requested contract. Record the model
and tier per accepted answer, so weak-tier items can later be selected without rereading everything.

## Redaction is a guard, not an instruction

Private wikis retain full relevant content and source-supported identifiers by default. The policy
is owned by `wiki-maintenance`; this section owns its enforcement boundaries. Redaction applies only
when an owner explicitly requests an identifier restriction. It is not an automatic response to PII
or clinical content.

- Apply any explicit identifier restriction deterministically as model answers enter the system,
  before deriving filenames, writing records or rendering views. Include typed fields, free text,
  citations, audit views and whole roll-up records; changing only display text is insufficient.
- Use typed identifier targets, never a blind digit hunt that corrupts dates, amounts or references.
  Report applied redactions by field and count; a default full-content run should not invent them.
- Enforce identity/project access and explicit path exclusions before a model or tool can read the
  source. Permission to include private information does not grant access to another identity's
  projects or to excluded credentials.

### Context crossings and evidence-bearing enrichment

Within an authorised context, clinical facts and full identifiers may contribute to any relevant
page, including indexes, family summaries and user-tier synthesis. Do not reduce a source page to
existence and dates. Access scoping, explicit source exclusions and any owner-requested identifier
restriction survive page-to-page and project-to-user-tier crossings, including tool reads. A model
instruction alone cannot enforce an access boundary; use the deployment's deterministic guards.

For deployments adopting evidence-bearing enrichment, a deterministic transform that **adds**
information (identifier completion, alias resolution, abbreviation expansion) also needs typed targets
and evidence. Record each decision's page, token,
chosen value, kind, source and resolution tier. Prefer evidence on the page, linked subjects and cited
sources; a wider search requires **kind and holder-or-issuer**: the candidate's kind matches what
the words beside the mention name, and its holder or issuer is named on the page, in the cited
document or in the source folder path. Complete only when both tests pass and the evidence identifies
one unambiguous candidate; otherwise leave the mention as an unresolved suffix. A completion citing a real document
belonging to someone else is worse than a suffix left alone. Never complete from suffix coincidence
alone. Apply the destination's identifier policy after enrichment.
The policy must survive filenames, free text, audit views and roll-ups, not just identifier tables.

### Writes into synced folders

Deployments adopting sync-safe publication use this write contract. Publish page updates in place;
never delete and recreate a wiki tree. Remove only stale pages the
system owns and can prove are obsolete, preserving manual content, backups required by the deployment
and editor state. A case-only rename is a rename: use an intermediate name where the filesystem needs
it, and compare identities according to that filesystem. Count sync conflict copies during reconcile,
including zero; report uncertain matches rather than deleting anything with a numeric suffix.
These protections belong in deployment code under the three-layer model, not in model instructions.

## Consuming a pinned release

A deployment resolves its skills from a **clone of this repo checked out at a release tag**, named in
its own config. That pin is the deployment's promise to itself: unattended jobs run a reviewed version
of the method rather than whatever is newest. Two failures make the promise hollow, and both are
silent — which is why the consumer side needs its own rules rather than trusting the tag.

**A pin nothing enforces is documentation.** If the deploy does not check the named ref out, advancing
the pin edits a file and changes nothing: the clone stays where it last was, the pinned tier still
*resolves*, and jobs keep running an old method with nothing failing. Only a deep health probe notices,
and its natural advice ("redeploy") is exactly what does not help. So the deploy must materialise the
pin **as a hard gate** — a release that cannot obtain its skills does not activate, because activating
it runs new code against old method with nothing saying so. Fetch the tag without `--force`: a released
tag that moved upstream must fail loudly rather than substitute a commit nobody reviewed.

**Verify before the switch, not after.** The directory jobs read is live: on an always-on machine a
scheduled job can start at any moment, so checking the candidate out and *then* verifying leaves a
window in which production runs an unverified tree. Materialise the candidate somewhere throwaway
(a detached worktree), verify it there, and only then move what jobs read. A first-ever clone is the
same hazard — populate it only with a verified commit.

**Verify against what the deployment actually consumes**, which is narrower and more specific than
"the release looks fine": the skills its jobs declare, the archetype paths its prompt templates derive
from, and — the one that matters most — the **placeholders those templates use**. Placeholder
substitution typically replaces the fields it is given and leaves unknown tokens verbatim, so an
archetype that grows a field the deployment does not supply ships `{like_this}` into a live prompt with
no exception and no log line. A deployment that renders an upstream field under a different local name
should *declare* that translation, so a genuinely new upstream field is a finding rather than silent
corruption. Run the check where a bad pin can still be stopped — on the change that advances it, and
again on the machine, since the first can be bypassed and a tag can move between them.

**Judge drift on content, not the tag.** A release whose changes never touch the archetypes a
deployment mirrors is not drift for that deployment, and flagging it trains an operator to re-stamp
without looking; a real upstream edit must not be able to hide behind a mechanical tag bump.

**Keep the fallback visible.** A deployment that falls back to a bundled copy when the pinned clone is
unavailable is running a method version nothing verified. That may be the right trade for availability,
but per *Fail loud, never silent* it is a named state, never a green one — and a host that genuinely
expects the pinned tier is entitled to refuse to run at all rather than substitute silently.

## Surfacing: the raised-item lifecycle

A job that finds something it cannot safely resolve **escalates** it — a `needs_a_look` item. The
review of the reference deployment found the sharpest, most persistent failure here: a job re-raised
the *same* items week after week, because nothing it raised ever re-entered the next run. A dashboard
"Resolve" only marked a notification seen; the job had no memory of what was already open, so it
rediscovered and re-surfaced it every pass. This is a **framework-level contract**, not a deployment
detail — any AI-OS deployment reproduces the defect unless the spec requires the lifecycle:

- **Every escalation has a stable key** — a normalised function of the item + its reason class + the
  **subject the concern is about** (not its content hash, which changes whenever the evidence does, and
  would mint a new identity instead of matching the existing concern) — so "the same concern" is
  recognisable across runs even as wording drifts. The evidence hash is stored *alongside* the key, for
  change-detection, not folded *into* it.
- **The key's subject is what the question is about, which is often not the file it was found in.**
  Some concerns *are* per-file ("this scan will not open"); many are about an entity a batch mentions
  over and over — a person under an unfamiliar name, an unrecognised account, a body the folder has
  never seen — and there the file is evidence, not identity. Keyed by path, one such concern mints one
  item per file that mentions it, and a batch of eighty documents raises eighty items with one answer
  between them. Key those on the entity, carry the *evidence* as a list that grows as more files
  land — of paths, or of the content ids the archetype keys sources by, whichever identifies a
  source there — and the second file references the open item instead of raising a new one. This is the
  same defect the lifecycle exists to close, one level down: re-raising across *files* rather than
  across *runs*, and the ledger alone does not catch it because every item is genuinely new.
- **A batch pass answers what it can from the batch before it raises.** Where a whole run is visible
  at once (a reduce pass over every entry, a reconcile over the whole wiki), an entity that is
  unfamiliar in one item is often resolved by another in the same batch. Resolve there and raise the
  residue; a job that raises per-item questions its own batch already answered is loud without being
  informative.
- **The deployment persists raised items** with a status (`open | resolved | dismissed`); the human's
  resolution actions (a dashboard button, a reply) write that state. Escalations are durable records,
  not fire-and-forget notifications.
- **The ledger of open, recently-resolved, and dismissed items is injected into every gather context**
  (as a `previously_raised` list, or whatever the deployment names it), each entry carrying its status
  and evidence hash. The prompt templates are written against it: **never re-raise an item that is open
  or dismissed** — reference it — and reopen a *resolved* one only when its evidence hash shows the
  underlying facts have changed (then say what changed). Dismissed means the human judged it a non-issue;
  it stays suppressed like an open one.
- **Owner testimony is injected into every gather context as well.** Every ingest and every reconcile
  of a project receives the text of every owner confirmation record in the project's folders (and any
  testimony page the deployment keeps), and every `synthesise` and `reconcile` of a user vault receives
  the records of **every project its identity may access**, under the same access rule; each within the
  testimony's own bounded budget. Anything that does not fit, or cannot be read, is named. This has to
  happen on every run because a source reaches the model only once: after its first run it is
  unchanged, ingest never sees page bodies, and reconcile sees an index of sources, not their text.
  Without the pin, the next job on the same topic has forgotten what the owner settled and raises it
  again. A user vault's synthesis has a second reason: a project page carries a record's fact as
  `derived`, so without the records the synthesis cannot tell what the owner settled from what a
  document says.
- **Escalations are decidable in one step.** Each carries a `what_would_resolve` — one sentence naming
  the single decision or action that closes it — and, where the job can name it, an optional
  `proposed_action`. A bare "please check this" is not an escalation; it is noise.
- **An observation is a wiki write, not an alert.** An item is *raised* only when there is a physical
  act the owner must perform that the system cannot; that act is named in `owner_action`. Otherwise
  `owner_action` is null, the item is **recorded** rather than queued, and the page the run wrote is
  where the observation is read. The two fields are not duplicates and the difference is the whole
  mechanism: `what_would_resolve` is what makes the item stop being true — which a later run, or the
  clock, may satisfy — while `owner_action` is the part of that only a person can do. So
  `owner_action` is always a subset of `what_would_resolve`, and its **null** is the load-bearing
  value: it is the one thing `what_would_resolve` cannot express, because "Wren's page is updated
  after the appointment" is a real resolution that asks nothing of anybody today.
  This supersedes the calibration it replaces ("a true action is rare; when in doubt, inform quietly").
  A rule phrased in adverbs is re-judged every run; a rule phrased as a question about who can act has
  an answer. The reference implementation ran the older wording for months and still reached a queue
  where five of eight open alerts were observations its own wiki had already recorded more currently
  than the alert did.

This closes the loop the gate opened: the gate decides whether to spend a model call; the ledger
decides whether a *finding* is new. Together they are why a healthy folder is both cheap and quiet —
nothing runs when nothing changed, and nothing is surfaced twice.

### Reporting levels (a deployment-set policy)

The lifecycle above says what is raised. A deployment may also set **where each notification goes**. The
default is unchanged: a deployment that sets no policy surfaces items as before. A deployment that sets one
uses three levels, and each level holds less than the one before it:

- **The log holds every notification.** A run's summary, an item that was recorded and not queued, and an
  item that was held back are all rows in it, each with the reason it went no further. The log is for
  debugging, for checking a policy against past runs, and for another agent to read; give it one read-only
  query.
- **The surface a person reads holds only what a person can act on**, and the system's own health. An
  observation, a run summary and a "told, not asked" notice stay in the log.
- **An interrupting channel carries only a named event**: a short closed list the deployment sets, such as a
  system error or a document the run could not place. The deployment's code sets the event, from a fact it can
  prove (three failed runs in a row, a document still in the inbox after a run that finished). A model never
  sets an event that is sent, and no priority value makes a notification interrupt.

Two rules make the policy hold, and both are enforcement, so they live in the deployment's code:

- **The gate on a model's items is code.** *An observation is a wiki write, not an alert* is a rule a prompt
  states and a model sometimes breaks. A deployment that wants no questions classifies each `needs_a_look`
  item in code and queues only one that names a physical act; every other item is written on its page and
  counted in the run's summary. An item the code raises itself, from a fact it proved, is not gated.
- **A new event starts below the interrupting channel.** A deployment that adds an event a model can name
  (a milestone: the end of a piece of work, or a large change of direction) shows it on the surface for a
  trial period and reads the log before it lets the event interrupt anyone.

## Tiers and identities

Two concepts the archetypes above rest on:

- A **project** is a maintained folder. An **identity** is an access principal — a person — that may
  own projects and receive a synthesis. Access is **one rule** (do the requester's tags intersect the
  target's?) applied at every boundary: which jobs an identity may trigger, which accounts a service
  reads, and which wikis a synthesis may see. One rule, single-homed in the deployment, so it can
  never drift between surfaces.
- Wikis come in two **tiers**. A **project-tier** wiki is strictly self-contained: it never names or
  links another project, and its project files every new item within itself, never routing one to
  another project ([the `wiki-maintenance` rule](skills/wiki-maintenance/SKILL.md#rules-that-keep-it-safe)).
  A **user-tier** wiki, one per identity, is the only place cross-project links live: it is
  *synthesised over* the project wikis that identity
  may access, reads them, and never writes back into them. Isolation is by construction: the
  synthesis job's gather only ever presents the wikis, and the owner confirmation records, of the
  projects the access rule allows, so a cross-tier leak cannot happen downstream of it.
- **A cross-project migration is suggested, never made by a job.** While a folder is being prepared,
  a curation round may stage one in the migrations folder through plan rows the owner approves
  ([`folder-curation`'s staging rule](skills/folder-curation/SKILL.md#3-propose-the-only-model-step)),
  and the folder is onboarded only once that folder is empty. Once a folder is maintained, the
  user-tier synthesis suggests them: it is the one pass that reads both sides, so it is where a file
  one project holds for another is noticed. It raises the move as an escalation, with its evidence,
  for the owner to make by hand or decline (the user-synthesis archetype's optional `migration`
  field), and never moves a file itself; a deployment surfaces the suggestion and executes no
  guarded cross-project move. No job in either tier moves a file between projects.

Onboarding an *identity* (as opposed to a project) is its own skill — **`user-onboarding`** — because
a user vault is a different shape from a project wiki: its storage is owned differently (see *Storage
ownership*, below), it is a single self-contained vault rather than a wiki subfolder, and it carries
distinct content areas. See `plugins/ai-os/skills/user-onboarding` for the flow and *The type-1 user vault* for the
shape it stamps.

### Storage ownership

A binding prerequisite, because it shapes step one of identity onboarding. **User-tier and project
folders are created in the *user's own* cloud account and *shared into* the worker** — never created
on the worker's account. The handshake: the user creates the folder under their own identity, shares
it to the worker (`<worker-account>`), and the worker accepts the invite; the deployment then maps the
shared-in path in its per-host path config. This keeps the storage on the user's own plan and the
ownership with the user (they can revoke access, and their data never sits on the worker's quota). A
deployment that materialises folders on the worker has inverted the model.

### The type-1 user vault

The user-synthesis archetype writes into a **single self-contained vault** — the *user vault* (a
"second brain"), one per identity, named distinctly (`<Identity> Second Brain`). Unlike a project,
**the folder itself is the vault** (no wiki subfolder), and it is organised into a fixed skeleton of
**numbered areas**, each carrying a same-name *folder-note* (a high-level summary + how-to-read; the
[Obsidian Folder Notes](https://github.com/LostPaul/obsidian-folder-notes) convention). The skeleton:

```
<Identity> Second Brain/
├── <Identity> Second Brain.md   root folder-note: what this is + how to read
├── 00 Index/                    the map into the areas below (system-maintained)
├── 01 Knowledge/                DERIVED — synthesise owns it; an emergent, multi-layer, INCREMENTALLY
│                                evolved cross-project hierarchy (never regenerated wholesale)
├── 02 Ideas/                    AUTHORED — flat, comprehensive, atomic idea pages captured via the
│                                interactive surfaces (never hand-edited in the vault, never archived)
├── 03 Reports/                  AI-generated point-in-time documents, date-binned (03 Reports/YYYY/MM/)
├── 09 Schema/                   the vault's constitution: organising principles + stability rules,
│                                and the page kinds (one professional and one contract each)
├── 10 Log/                      append-only run history
├── _Audit/                      the audit tier, deployment-written and never hand-edited: the
│                                rationale file and the acceptance record (the synthesis never writes it)
└── .obsidian/                   the editor setup, built from the method's manifest at onboarding
                                 (wiki-maintenance, The editor setup); device state excluded
```

Every page the synthesis writes is one **page kind** under the core wiki rule: one professional and one
contract per kind, named in `09 Schema` and agreed at onboarding (`user-onboarding`, *The page kinds*).
How the rule bends for a vault, per kind rather than per page and with no sections by responsibility,
is [`wiki-maintenance`'s *The rule in a user vault*](skills/wiki-maintenance/SKILL.md#the-rule-in-a-user-vault).
The synthesis reads the accessible projects' owner confirmation records as well as their wikis, and
never writes one anywhere
([`user-synthesis`, *Owner confirmation records*](skills/project-onboarding/archetypes/user-synthesis/README.md#owner-confirmation-records)).

Three areas, three determinism stories: **Knowledge** is model-derived but **incrementally evolved**
(the synthesis reads the current tree and makes minimal stable changes, preserving page paths so links
survive — it must never rebuild the vault wholesale); **Ideas** are owner-authored, captured through
the interactive layer as atomic one-idea-per-file pages; **Reports** are AI documents the synthesis
never touches. The asymmetric-linking rule: Ideas may link Knowledge, but **Knowledge never links
Ideas** (it stitches consolidated cross-project understanding, not un-incubated ideas). A matured idea
is **promoted to a project**, which the synthesis then stitches into Knowledge — Ideas are never folded
directly into Knowledge (Knowledge is derived-only).

Because Knowledge is incrementally evolved, the user vault can **drift** from its sources — so the
archetype is a `synthesise`/`reconcile` **pair**, not a lone job (the twin rule below).

## Scheduling: reactive vs periodic

- **`ingest` is reactive** — a short-interval poll (or an event wake) that runs the gate; idle ticks
  no-op for free. The deployment supplies the timer.
- **`reconcile` is periodic** — a fixed cadence (e.g. weekly). It is a whole-wiki pass that isn't
  triggered by a single change, so it stays on a clock.
- **`synthesise` is reactive; `reconcile` is its periodic twin.** The twin rule: a `reconcile`-style
  periodic pass exists **only** when the maintained artefact is built *incrementally* and can therefore
  drift from its source. A full-rebuild job regenerates everything from current sources on every run,
  so there is nothing to drift and one gated job suffices; an archetype that later turns incremental
  (usually for cost) re-earns its periodic full pass at that moment. **The user-synthesis archetype is
  the worked example of that rule:** its user vault began as a full rebuild (no twin), then turned
  incremental so its Knowledge tree would survive across runs (paths stable, links intact) — and at
  that moment it re-earned its twin. So today it is a pair: a reactive `synthesise` that evolves the
  Knowledge slice a source change touches, and a periodic `reconcile` that reckons the *whole* vault
  against *all* accessible sources (prune cruft, repair broken cross-refs, confirm the `09 Schema`
  stability rules still hold) — the same incremental-write contract, differing only in breadth and
  cadence. Reconcile runs on a clock, not on the reactive gate.

## Preparing a folder before onboarding

A lived-in folder can arrive **prepared** rather than cold. Preparation happens in an interactive
session before any job runs, and nothing in the owner's material changes in it without the owner's
approval. Its sequence, who decides at each step and the tools that do the exact parts belong to
[`pre-onboarding`](skills/pre-onboarding/SKILL.md): in outline, audit and approved tidy-up rounds
(`folder-curation`), the full text of every document and a card for each, an assessment of the structure that
re-organises only the folders the owner approves, the wiki (`wiki-onboarding` under the core wiki rule), a readiness
check, then the hand-off to `project-onboarding`.

What this design relies on is where preparation ends. A prepared folder meets
[the hand-off contract](skills/pre-onboarding/SKILL.md#the-hand-off-contract), and carries
machine-readable twins of its rulebook and Schema ([the settings twins](skills/pre-onboarding/SKILL.md#the-settings-twins))
that code reads in place of prose, each stale once its source changes. `project-onboarding` takes cold
and prepared folders in one flow: it checks a prepared folder against the contract, never rebuilds
it, and seeds the jobs from the state preparation left, so the first gate tick is a no-op rather than
a second ingest of every document. The three layers hold unchanged: during preparation the tools the
skill bundles are the guards, as the deployment's code is for its jobs.

## Execution context constraints (why the indirection exists)

These shape any real deployment and are worth stating once, generically:

- **An unattended scheduler often cannot do what an interactive session can.** Writing a synced
  cloud folder, or reading calendar/contacts behind an OS privacy grant, may require a logged-in
  session that a background daemon doesn't have. The pattern: the scheduler **hops into a session
  that holds the capability** to do the write, and capability-bound reads (e.g. the calendar) are
  **decoupled via a deterministic snapshot** — a producer with the grant writes a snapshot file; the
  job reads the snapshot as a pure function of file + clock. The snapshot's freshness is modelled, so
  a missed producer run shows up as `stale`, not as silent emptiness.
- **Least privilege.** A job sees only what its config declares. Read-only stays read-only by
  construction where possible (no write path to misuse), not by a flag.
- **One login per machine; the context is isolated per call.** A model engine is logged in once on a
  machine, and that login serves every project and identity the machine works for. No project copies
  a login or token file: a copied token goes stale when the engine rotates it, and can log the main
  install out. What is isolated is each call's context: a call sees nothing from another project (no
  history, memories, sessions or instructions), has only the tools its job declares, and any outcome
  that is not an answer is a named state, never taken for one. What a call is shown is still the
  access rule's to decide (*Tiers and identities*), whatever login makes it. Check the isolation
  before relying on it, with a call that must name nothing from another project; how the preparation
  tools do that is [`pre-onboarding`'s engine isolation](skills/pre-onboarding/SKILL.md#engine-isolation).

## What this gives you

A folder that maintains itself: drop a document in, and within one gate interval its wiki absorbs it;
change nothing and nothing runs. The conventions live in one public home (the skills); the design
lives here; a deployment is just an instance that supplies a timer, storage, and a model runner and
follows this shape. Onboard a new folder by stamping the file-ingest archetype — see
`plugins/ai-os/skills/project-onboarding`. A lived-in folder is adopted through `pre-onboarding`,
which runs `folder-curation`: audited, tidied only as far as its owner chose, read in full, its wiki
built and accepted, then onboarded.
