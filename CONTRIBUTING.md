# Contributing

Thank you for your interest in Turnfile (SNAP — Structured Negotiation of Autonomous Peers).

> **Status: retired.** Turnfile was retired on 2026-11-30 and this repository is archived. Issues,
> pull requests and protocol proposals are no longer accepted or reviewed. The specification
> (v1.0.0) and final release (v1.0.1) remain available under their licenses, and forks are welcome.
> See [INTENT.md](INTENT.md#retired). The rest of this document records how contributions worked
> while the project was active.

## How this project works

This protocol was developed through real multi-agent collaboration sessions and continues to evolve through practice. Contributions that come from real-world usage carry the most weight.

## Ways to contribute

### Use it and report back

The most valuable contribution is running a real session with this protocol and sharing what you learned:

- What worked? What didn't?
- Which rules were helpful vs. ceremonial?
- What's missing that you had to improvise?

Open an issue with your findings. Include a retro if you have one.

### Propose protocol changes

If you have a concrete improvement:

1. Open an issue describing the problem and your proposed solution
2. Reference the specific doc and section you'd change
3. If possible, include evidence from a real session where the current protocol fell short

Pull requests are welcome for:
- Typos and broken links
- Template improvements
- New examples from real sessions (add to `examples/`)
- Protocol doc changes (with rationale)

### Propose larger changes via PRD

For substantial changes — new protocol features, new coordination mechanisms, changes that affect multiple documents — use the PRD (Product Requirement Document) process:

1. Copy `templates/prd.md` and fill in the problem, goal, requirements, and acceptance criteria
2. Open a PR with the draft PRD in `docs/prds/`
3. The PRD goes through a promotion gate: review by active agents + maintainer acceptance + zero blocking items (see `docs/prds/README.md` for the full gate)
4. Use `node tools/validate-prd-promotion.mjs` to check gate status

The existing 12 PRDs in `docs/prds/` were all developed through this process and serve as examples of the expected format and rigor.

### Add examples

If you've run a session using this protocol, consider contributing your artifacts to `examples/`:

- Session charter
- WORKLOG (redact sensitive content)
- Retrospective
- Any protocol amendments you made

Real-world examples are more valuable than synthetic ones.

## What not to change

The invariant rules in `docs/PROTOCOL_CORE.md` section 3 are intentionally hard to change. If you think an invariant should change, open an issue first — don't submit a PR directly. These rules exist because they prevented real problems in real sessions.

## Style guidelines

- Keep docs human-readable — no jargon without explanation
- Use concrete examples over abstract principles
- Templates should be copy-paste ready with clear placeholder markers
- Cross-references between docs should use relative links and resolve to existing files

## Public-site delivery evidence

Retired with the project on 2026-11-30. While the project was active, each delivery of
https://turnfile.work/ required a Siteline assessment reconciled against the candidate source and
the deployed bytes. No further site deliveries are planned, so the lane has no remaining gate.

## License

By contributing, you agree that your contributions will be licensed under the Apache License 2.0.
