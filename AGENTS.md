# AGENTS.md — ai-tradecraft-skills

This repo is the **method**: a library of Agent Skills for AI-agent-driven work, organised by
**direction** — each direction a real Claude Code plugin under `plugins/<direction>/`. Today:
`coding` (the development-process discipline for coding agents), `ai-os` (skills and job
archetypes for a headless AI assisting system over a person's real folders), and `productivity`
(skills for individual AI-assisted work, starting with the `ai-writing-audit` check). Deployments consume
the repo as a **pinned dependency** — they resolve skills from a clone checked out at a release
tag and advance that pin deliberately. The ai-os direction's design is
[`plugins/ai-os/ARCHITECTURE.md`](plugins/ai-os/ARCHITECTURE.md); the reference deployment is
[`family-ai-os`](https://github.com/boshuthebuilder/family-ai-os). `CLAUDE.md` is a symlink to
this file — one source of truth, two filenames.

## Binding rules for working here

- **Generic, always.** No real owner, host, machine, or platform names in skills, archetypes,
  or prompt templates — the consumed method must read as method ("the owner", "the deployment",
  "an always-on machine"), never as one household's configuration. If an example needs a name,
  invent an obviously fictional one. The one deliberate exception: repo-level docs (this file,
  `README.md`, `plugins/ai-os/ARCHITECTURE.md`) may link the reference deployment by name, as
  they already do; and `.claude-plugin/marketplace.json`, `README.md` and `CHANGELOG.md` name the
  repository of an upstream plugin, because its entry must point there.
- **Upstream plugins are referenced, never copied.** The marketplace may list a plugin hosted in
  another repository, as a `github` source pinned to a release tag and that tag's full commit
  `sha`. Its skills stay in their own repository, outside this repo's lint and versioned
  interface; adding one or moving its pin is a MINOR release here (README *Upstream plugins*).
- **Skills are conventions, not code.** Enforcement (write guards, path checks, locks) belongs
  in a deployment's code; a skill *describes* intent. Don't write a rule into a skill that only
  code can hold — point to the three-layer model in `plugins/ai-os/ARCHITECTURE.md` instead.
  **The exception: operator tools a skill bundles for an interactive session.** Where a person runs
  the skill by hand and no deployment stands behind the session, the skill may carry the code that
  holds its rules, in its own `tools/` folder: `adversarial-review`'s
  `plugins/coding/skills/adversarial-review/tools/agy-review`, `ai-writing-audit`'s
  `plugins/productivity/skills/ai-writing-audit/tools/` (`audit.py`, `sync_check.py`), and
  `pre-onboarding`'s `plugins/ai-os/skills/pre-onboarding/tools/`. Such a tool is generic and
  settings-driven (no real names in code, fixtures or tests), installs no packages of its own (the
  standard library, or one dependency-free script), fails loud, and is documented beside the skill.
  The skill still states each rule, and a deployment's jobs never depend on the tool: a rule a job
  needs is held in the deployment's code.
- **One home per convention.** `wiki-maintenance` owns how a wiki is kept; archetypes own job
  shapes; `plugins/ai-os/ARCHITECTURE.md` owns the ai-os system design. Don't restate a
  convention in a second place — reference it.
- UK English in prose. Prefer editing existing files to adding new ones.

## Versioning — the consumer contract

Releases are **semver tags** `vMAJOR.MINOR.PATCH`, recorded in [`CHANGELOG.md`](CHANGELOG.md).
The versioned *interface* is everything a consumer may depend on:

- **skill names and their frontmatter contracts**, every skill's (for example `wiki-onboarding`,
  `wiki-maintenance`, `project-onboarding`, `pre-onboarding`, `ai-writing-audit`), and the
  `plugins/<direction>/skills/<name>/SKILL.md` layout. The frontmatter fields are `name`, `description` and,
  where a skill needs more than reading, `compatibility` (the Agent Skills field, 1 to 500 characters): what the
  runtime must provide. A skill that bundles `tools/` must have it, and so must the four the lint names
  that run a sibling skill's tools or need a shell; a skill that needs nothing beyond reading leaves it out. Adding the field to a skill is MINOR; a new REQUIREMENT stated in it (a tool the skill now needs) is
  judged like any other change to what the skill demands;
- **archetype directory layout** under
  `plugins/ai-os/skills/project-onboarding/archetypes/<archetype>/`
  (the file set: `README.md`, `jobs.yaml`, prompt templates, `scheduler.md`) and the
  `id == mode` rule;
- **prompt-template placeholders** — a deployment substitutes these at run time. The **required core**
  every template may use: `{date}`, `{gather_report}`, `{project_name}`, `{project_rulebook}`,
  `{wiki_dir}`, `{wiki_structure}`. Individual archetypes carry additional placeholders: the
  user-synthesis archetype **requires** `{current_knowledge}` (its existing Knowledge tree — required
  since v2.0.0; an empty substitution means a genuinely empty vault, never "feature absent"), and file-ingest templates accept optional `{page_contracts}` (empty retains legacy body output); the
  reconcile templates use an **optional** `{reconcile_findings}` (a pre-computed sweep worklist that a
  deployment without it substitutes with an empty block). Adding an *optional* placeholder is MINOR;
  introducing or making *required* a new placeholder is MAJOR;
- **the documented method** in [`plugins/ai-os/ARCHITECTURE.md`](plugins/ai-os/ARCHITECTURE.md)
  (the gate, the determinism boundary, the three layers, fail-loud) — the path is itself part of
  the versioned interface: a consumer resolves it there, not at the old root location.

**MAJOR** — any breaking change to the above: a rename, a removal, a placeholder a template now
requires, a semantic change to a documented rule. **MINOR** — additive: a new skill, a new
archetype, a new *optional* placeholder, a new section. **PATCH** — wording and fixes with no
contract change.

## Release protocol

An agent carries a reviewed change through steps 1 to 4 without waiting for the maintainer: an independent review
of the head commit has passed, and the `lint` workflow is green on that commit, and again on the merged commit before it is tagged. Step 5 needs a person's own
agents, so the release note says when it has not been done. A released tag is never moved.

1. Land the change on `main` via PR.
2. Move the `CHANGELOG.md` *Unreleased* entries under a new `vX.Y.Z` heading (date it), in the
   same PR or a follow-up commit.
3. Tag: `git tag vX.Y.Z && git push origin vX.Y.Z`.
4. Build the upload zips at the tag and attach them to the release: `python scripts/package_skills.py`, then
   `gh release create vX.Y.Z dist/*.zip --notes-from-tag` (or `gh release upload vX.Y.Z dist/*.zip` when the release exists). An
   agent that takes a skill by upload, not from the marketplace, gets it from there.
5. Check one skill by hand in each sandboxed agent the README names: it installs (Cowork) or uploads (ChatGPT),
   and it appears. CI cannot reach those agents, so a release that skips this step has not been checked there.

Consumers pin a **tag**, never track `main`. A deployment advances its pin deliberately (in its
own config, with its own review), so `main` here may move freely between releases — breaking
changes cost a MAJOR bump, not a coordinated migration. What "deliberately" requires of the
*consumer* — enforce the pin as a deploy gate, verify a candidate before the switch and against what
the deployment actually consumes, judge drift on content — is
[*Consuming a pinned release*](plugins/ai-os/ARCHITECTURE.md#consuming-a-pinned-release).
