# AGENTS.md

W3AG (Web3 Accessibility Guidelines) is a WCAG-style specification for wallet, transaction and DeFi interfaces, with React components and an audit CLI. This file tells coding agents how the repository is laid out and what not to break.

## Layout

| Path | What it is |
|------|------------|
| `README.md` | The specification summary: 4 principles, 14 guidelines, 57 success criteria (A, AA, AAA), plus FAQ |
| `guidelines/` | One markdown file per guideline, grouped by principle (`perceivable/`, `operable/`, `understandable/`, `robust/`). `guidelines/INDEX.md` lists them |
| `techniques/` | Implementation patterns with code (address display, gas estimation, network switching, token approval, transaction signing, wallet connection) |
| `components/` | `@w3ag/react` source: 10 exported components, built with tsup. Not published to npm |
| `tools/audit/` | `w3ag-audit` CLI (single file, `w3ag-audit.ts`, no runtime dependencies). Published on npm as 0.1.0 |
| `plugins/w3ag-audit/` and `.claude-plugin/` | Claude Code plugin and marketplace entry that wrap the audit CLI |
| `docs/` | Source of the GitHub Pages site at https://nirholas.github.io/w3ag/ (`index.html` is hand-edited static HTML, Pages builds from `main` `/docs`) |
| `llms.txt`, `llms-full.txt` | Summaries for AI crawlers, served from the repo only |

## Commands

```bash
# Audit CLI (Node 22.20+ or 24.5+)
cd tools/audit
npm install
npm run lint     # tsc --noEmit
npm run build    # tsc -p tsconfig.json, writes dist/
npm test         # runs the auditor over the whole repository

# Components
cd components
npm install
npm run typecheck
npm run build    # tsup index.ts --format cjs,esm --dts
```

`components/` has no test files yet (`vitest run --passWithNoTests`).

## Rules

- Keep counts consistent everywhere they appear (`README.md`, `docs/index.html`, `llms-full.txt`): 4 principles, 14 guidelines, 57 success criteria, 21 audit rules. Recount from the files when you change a criterion or a rule.
- A new audit rule goes in the `RULES` array in `tools/audit/w3ag-audit.ts` and in the matching level table in `tools/audit/README.md`.
- Code samples in the README and `docs/` must use the real prop names from `components/*.tsx`.
- The `LICENSE` file is proprietary (all rights reserved). Do not change it or describe the project as having another license.
- Do not add or edit anything under `.github/workflows/`.
- Do not claim `@w3ag/react` or `@w3ag/wagmi` is published. Only `w3ag-audit` is on npm.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).
