# Getting started with w3ag

W3AG (Web3 Accessibility Guidelines) is a WCAG-style set of guidelines for wallet, transaction and DeFi interfaces. This guide runs the audit tool and points to the specification and components.

## Audit a project

`w3ag-audit` is published on npm. It needs Node 22.20 or later, or 24.5 or later.

```bash
npx w3ag-audit ./src
```

It scans `.tsx`, `.jsx`, `.ts` and `.js` files and prints violations by level. Exit code `0` means no Level A violations, `1` means Level A violations were found, `2` means an error such as an invalid path.

```bash
npx w3ag-audit ./src --json       # machine-readable output for CI
npx w3ag-audit ./src --no-color   # plain output for CI logs
```

The full rule list is in the [audit tool README](https://github.com/nirholas/w3ag/blob/main/tools/audit/README.md).

## Read the specification

The success criteria are tabulated in the [README](https://github.com/nirholas/w3ag#the-four-principles). Per-guideline pages are in [`guidelines/`](https://github.com/nirholas/w3ag/tree/main/guidelines) and code patterns are in [`techniques/`](https://github.com/nirholas/w3ag/tree/main/techniques).

## Use the React components

`@w3ag/react` is not on npm yet. Clone the repository and copy or build from `components/`:

```bash
git clone https://github.com/nirholas/w3ag.git
cd w3ag/components
npm install
npm run build
```

## Next steps

- [Examples](./examples.html) shows requests to the hosted MCP server.
- The [README](https://github.com/nirholas/w3ag#readme) is the complete reference.
- Found a problem? [Open an issue](https://github.com/nirholas/w3ag/issues).
