# Domain Docs

How the engineering skills should consume this repo's domain documentation when exploring the codebase.

## Before exploring, read these

- **`docs/decisions/`**: this repo's ADRs. `docs/decisions/README.md` is the index, one line per decision; read the records that touch the area you're about to work in. A record with the line «Заменено: NNNN» is superseded: read the newer one instead.
- **`docs/ARCHITECTURE.md`**: the layers, the send-error policy and where new things go.
- **The glossary**: one context, so one GLOSSARY file at the repo root. It does not exist yet.

There is no `docs/adr/` and none is to be created: a new decision is the next numbered file in `docs/decisions/` plus its row in the index, by the rules at the top of that index.

While the glossary does not exist, **proceed silently**. Don't flag its absence; don't suggest creating it upfront. The `/domain-modeling` skill creates it when the first term actually gets resolved.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as the glossary defines it. Don't drift to synonyms the glossary explicitly avoids. Until there is a glossary, use the words of `docs/ARCHITECTURE.md` and of the decisions.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing decision, surface it explicitly rather than silently overriding:

> _Contradicts decision 0004 (no retry after a send that may have gone), but worth reopening because…_
