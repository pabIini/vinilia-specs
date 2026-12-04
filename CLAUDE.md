# Vinilia specs repository – agent instructions

- Write **everything in English**.
- Business specs live in `openspec/specs/business/` and must contain **no technical content**.
- Technical specs live in `openspec/specs/technical/`; ADRs, diagrams, stories and the service registry live in `openspec/technical/`.
- Changes mirror the hierarchy: `openspec/changes/<id>/specs/business/...` or `.../specs/technical/...`.
- Every business spec change must also update `openspec/business/overview.md` in the same commit.
- OpenSpec is pinned in `package.json` (Node >= 22.20). Run `npm install` once, then always `npx openspec ...` (never a global or `@latest` CLI).
- Run `npx openspec validate --all` before proposing a commit.
- Never change accepted ADRs; supersede them with a new ADR.
- Git conventions (see the `git-conventions` skill): branch `<type>_<ID>`, commits `<type>(<ID>): <Description>`, PR title `<type>(<ID>): <Business description>` plus a general description. The user provides the ID. `main` is protected: changes go through a PR.
