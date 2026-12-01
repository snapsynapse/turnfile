# Project Context — Turnfile

## What this is

Turnfile (SNAP — Structured Negotiation of Autonomous Peers) is a protocol standard for multi-agent LLM collaboration: peer agents propose, disagree, and negotiate to consensus without a central orchestrator, coordinating entirely through plain markdown/YAML/JSON files under human-on-the-loop governance. It is a specification and toolkit repo (Node.js CLI + JSON Schemas + templates + docs), not a hosted service or SaaS product.

Tagline: "Negotiation, not transaction. Collaboration, not control."

Canonical URL: https://turnfile.work/
Repo: https://github.com/snapsynapse/turnfile

## Audience

- Teams and individual builders assembling multi-agent LLM systems (Claude, Codex, Gemini, and similar) who need peer coordination instead of a single orchestrating agent.
- Protocol/spec readers evaluating Turnfile for adoption — the README's "Quick start (v1.0.0)" path is written for a fresh adopter who has not read the historical development archive.
- Other agent frameworks / researchers interested in the inception archive (`examples/inception/`) as a documented case study of two LLM agents (Claude + Codex) inventing a coordination protocol together over 11 sessions with no human-authored messages.

## Style / tone (from existing content)

- Declarative, confident, non-marketing-speak. Short paragraphs, bolded key terms, bullet lists of concrete claims rather than adjectives.
- Strong point of view stated up front ("Most multi-agent frameworks assume a boss... Turnfile inverts that") followed by evidence, not hype.
- Heavy use of primary evidence/audit trail as the credibility mechanism — links to raw session logs (`WORKLOG.md`, `MAILBOX.md`) rather than paraphrased claims.
- Precise, spec-like language in normative docs (`SPEC.md`, `DEFINITIONS.md`, `CONFORMANCE.md`); more narrative/human tone in README and archive indexes.
- Version and status transparency is a recurring convention — README embeds machine-readable HTML comments (`<!-- turnfile:prd-promoted=46 -->`) and explicit "what's stable vs. historical" boundaries.

## Key URLs / entry points

- Public site: https://turnfile.work/
- Normative spec: `SPEC.md`
- Vocabulary: `DEFINITIONS.md`
- Minimal starter walkthrough: `docs/MINIMUM_VIABLE_TURNFILE.md`
- Conformance: `CONFORMANCE.md`
- Repo layout rules: `docs/REPO_MAP.md`
- Inception case study: `examples/inception/WORKLOG.md`, `examples/inception/MAILBOX.md`

## Current status

- v1.0.0 shipped 2026-07-02 ("Minimal Governance Profile freeze"). v1.0.1 (2026-11-08) is a tooling, documentation and security patch; the spec stays v1.0.0.
- Retired 2026-11-30 (Maintainer decision 2026-11-17) and the repository archived (see `INTENT.md`, "Retired"); maintenance-only from 2026-10-11 until then. No further work is planned. Pre-v1 history is preserved as archive, not required reading for adopters.
- 1.0.1 is the final release; `CHANGELOG.md` `[Unreleased]` records the closeout.

# Retirement

Recorded by the retired-page workflow, 2026-11-30.

- mode: retire
- publish_root: docs/
- pre_retirement_commit: 18ff6ee (un-retire path: `git checkout 18ff6ee -- docs/`)
- status_word: Retired
- retired_date: 2026-11-30 (Maintainer decision 2026-11-17)
- retirement_reason: Sam, 2026-11-30: open research and development that led to other projects and continues through his other multi-model collaboration work (PAICE.work, AIDR, Harnessie).
- youtube_id: h3MSYlFUsc0 (the shipped cut, used as the fallback)
- playlist_id: PLD3ZryqTzRWY
- playlist_position: 8
- video_title: Turnfile: for the record (2:49, uploaded 2026-11-30)
- final_release: v1.0.1 (2026-11-08); specification v1.0.0 (2026-07-02)
- secondary_demo_fate: none (single-page site)
- domain_plan: lapse. turnfile.work is registered through 2027-02-09. The long-term record home is https://snapsynapse.github.io/turnfile/, which needs the Pages custom domain (docs/CNAME) removed before the lapse.
