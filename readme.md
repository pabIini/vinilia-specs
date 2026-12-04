# Vinilia – Specifications

Central specifications repository for **Vinilia**. Everything is written in English.

Start with [`openspec/business/overview.md`](openspec/business/overview.md) for a plain-language description of the application.

## Structure (everything lives under `openspec/`)
| Path | Content | Owner agent |
|------|---------|-------------|
| `openspec/business/overview.md` | Functional overview, updated on every change | business-solution |
| `openspec/specs/business/` | Business specs (OpenSpec) | business-solution |
| `openspec/specs/technical/` | Technical specs (OpenSpec) | tech-architect |
| `openspec/changes/` | In-flight changes (business or technical) | both |
| `openspec/technical/adrs/` | Architecture Decision Records | tech-architect |
| `openspec/technical/diagrams/` | Flow and process diagrams (Mermaid) | tech-architect |
| `openspec/technical/stories/` | Development stories | tech-architect |
| `openspec/technical/services.md` | Services and their repositories | tech-architect |

## Workflow
Business change → validate → update overview → approve → archive → technical design (ADRs, specs, diagrams) → approve → stories → implementation in service repositories.

## Setup
Requires Node >= 22.20. OpenSpec is pinned in `package.json`:

```bash
npm install
npx openspec validate --all
```

Upgrade OpenSpec through a PR: `npm install -D -E @fission-ai/openspec@<version>`, then `npx openspec update`.
