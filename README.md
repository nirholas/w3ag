# W3AG: Web3 Accessibility Guidelines

W3AG is a set of WCAG-style accessibility guidelines for crypto wallets, transaction signing and DeFi interfaces, shipped with React components and a command-line audit tool (`w3ag-audit`) that scans React and TypeScript code for violations.

It covers the barriers WCAG does not: 42-character hex addresses, transaction review screens, time-limited DeFi actions, token approvals and gas estimates. The specification has 4 principles, 14 guidelines and 57 success criteria at levels A, AA and AAA.

## Quick start

Audit a React or TypeScript project against W3AG (published on npm as [`w3ag-audit`](https://www.npmjs.com/package/w3ag-audit), needs Node 22.20 or later, or 24.5 or later):

```bash
npx w3ag-audit ./src
```

The tool exits `0` when no Level A violations are found, `1` when there are some, and `2` on an error. Add `--json` for machine-readable output. See [`tools/audit/README.md`](tools/audit/README.md) for every rule.

To read the specification, start with the [success criteria below](#the-four-principles) or the per-guideline pages in [`guidelines/`](guidelines/INDEX.md) and the code patterns in [`techniques/`](techniques).

---

## Why W3AG?

Web3 introduces unique accessibility barriers that traditional [WCAG guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/) don't address:

- **42-character hex addresses** are unreadable by screen readers and impossible to verify for users with cognitive disabilities
- **Transaction signing flows** present critical security information in ways that exclude users with visual or cognitive impairments
- **Time-sensitive operations** (auctions, liquidations, MEV) discriminate against users who need more processing time
- **Seed phrase management** creates barriers for users with motor impairments or memory difficulties
- **Gas and fee estimation** interfaces assume visual parsing of complex, dynamic information

Over 1 billion people globally live with disabilities. Web3 should be for everyone.

---

## Specification Structure

W3AG follows the W3C's proven accessibility framework:

```
Principles (4)
  └── Guidelines (14)
        └── Success Criteria (57)
              └── Techniques & Patterns
```

### Conformance Levels

| Level | Description |
|-------|-------------|
| **Level A** | Minimum accessibility. Removes the most severe barriers. |
| **Level AA** | Recommended baseline. Addresses significant barriers. |
| **Level AAA** | Enhanced accessibility. Optimal experience for all users. |

---

## The Four Principles

### 1. Perceivable
Blockchain information and UI components must be presentable in ways all users can perceive.

### 2. Operable  
Wallet connections, transaction signing, and DeFi interactions must be operable by all users.

### 3. Understandable
Transaction details, risks, and outcomes must be understandable to users with cognitive disabilities.

### 4. Robust
Web3 applications must work reliably with assistive technologies and alternative input methods.

---

## Guidelines Overview

### Principle 1: Perceivable

#### 1.1 Address Accessibility
Blockchain addresses must be presented in accessible formats.

| SC | Level | Requirement |
|----|-------|-------------|
| 1.1.1 | A | Addresses have text alternatives (ENS, labels, or truncated formats with full address available) |
| 1.1.2 | A | Address checksums are communicated non-visually |
| 1.1.3 | AA | Addresses can be announced by screen readers in digestible chunks |
| 1.1.4 | AAA | Users can set preferred address display formats |

#### 1.2 Transaction Clarity
Transaction details must be perceivable through multiple senses.

| SC | Level | Requirement |
|----|-------|-------------|
| 1.2.1 | A | Transaction type (send, swap, approve, etc.) is clearly labeled |
| 1.2.2 | A | Token amounts use readable number formats with units |
| 1.2.3 | AA | Gas estimates include text descriptions, not just visual indicators |
| 1.2.4 | AA | Transaction simulations provide text-based outcome summaries |
| 1.2.5 | AAA | Risk levels are communicated through multiple modalities (text, color, sound) |

#### 1.3 Asset Identification
Tokens and NFTs must be identifiable without relying solely on visual recognition.

| SC | Level | Requirement |
|----|-------|-------------|
| 1.3.1 | A | Tokens have accessible names, not just ticker symbols |
| 1.3.2 | A | NFT images have meaningful alt text |
| 1.3.3 | AA | Token contract addresses are verifiable through accessible means |
| 1.3.4 | AAA | Asset metadata includes structured accessibility descriptions |

#### 1.4 Visual Presentation
Color, contrast, and visual hierarchy meet accessibility standards.

| SC | Level | Requirement |
|----|-------|-------------|
| 1.4.1 | A | Positive/negative values don't rely on color alone |
| 1.4.2 | AA | Price charts have non-visual data access |
| 1.4.3 | AA | Contrast ratios meet WCAG 2.2 AA standards |
| 1.4.4 | AAA | UI supports high contrast and dark/light modes |

---

### Principle 2: Operable

#### 2.1 Wallet Connection
Wallet connection flows must be fully keyboard and switch accessible.

| SC | Level | Requirement |
|----|-------|-------------|
| 2.1.1 | A | Wallet selection is keyboard navigable |
| 2.1.2 | A | Connection modals trap focus appropriately |
| 2.1.3 | AA | QR code connections have keyboard alternatives |
| 2.1.4 | AAA | Voice-controlled wallet connection is supported |

#### 2.2 Transaction Signing
Users must be able to review and sign transactions using assistive technology.

| SC | Level | Requirement |
|----|-------|-------------|
| 2.2.1 | A | Sign/reject buttons are keyboard accessible |
| 2.2.2 | A | Transaction review content is screen reader accessible |
| 2.2.3 | AA | Users can adjust time limits for signing |
| 2.2.4 | AA | Multi-step signing processes maintain state |
| 2.2.5 | AAA | Hardware wallet flows support screen readers |

#### 2.3 Time-Sensitive Operations
DeFi operations must accommodate users who need more time.

| SC | Level | Requirement |
|----|-------|-------------|
| 2.3.1 | A | Users are warned before time-sensitive actions |
| 2.3.2 | AA | Auction/swap deadlines can be extended where possible |
| 2.3.3 | AA | Slippage warnings give adequate response time |
| 2.3.4 | AAA | Time-critical operations offer accessibility modes |

#### 2.4 Navigation
DeFi dashboards and portfolio views must be navigable.

| SC | Level | Requirement |
|----|-------|-------------|
| 2.4.1 | A | Skip links bypass repetitive token lists |
| 2.4.2 | A | Focus order follows logical transaction flow |
| 2.4.3 | AA | Portfolio sections have heading structure |
| 2.4.4 | AAA | Keyboard shortcuts don't conflict with assistive tech |

---

### Principle 3: Understandable

#### 3.1 Readable Transactions
Transaction information must be understandable to users with cognitive disabilities.

| SC | Level | Requirement |
|----|-------|-------------|
| 3.1.1 | A | Plain language descriptions accompany technical data |
| 3.1.2 | AA | Jargon terms (slippage, gas, nonce) have accessible definitions |
| 3.1.3 | AA | Transaction outcomes are stated in concrete terms |
| 3.1.4 | AAA | Complexity levels can be adjusted per user preference |

#### 3.2 Predictable Behavior
Web3 interfaces must behave predictably.

| SC | Level | Requirement |
|----|-------|-------------|
| 3.2.1 | A | Wallet connection doesn't auto-trigger transactions |
| 3.2.2 | A | Network switching requires explicit confirmation |
| 3.2.3 | AA | Token approvals clearly explain permissions granted |
| 3.2.4 | AAA | DeFi position changes are previewed before confirmation |

#### 3.3 Error Prevention & Recovery
Users must be protected from costly mistakes.

| SC | Level | Requirement |
|----|-------|-------------|
| 3.3.1 | A | Address validation prevents sends to wrong networks |
| 3.3.2 | A | Large transactions require explicit confirmation |
| 3.3.3 | AA | Simulation failures block transaction submission |
| 3.3.4 | AA | "Max" buttons warn about leaving gas reserves |
| 3.3.5 | AAA | Transaction history allows pattern-based anomaly warnings |

#### 3.4 Risk Communication
Users must understand risks before committing.

| SC | Level | Requirement |
|----|-------|-------------|
| 3.4.1 | A | Unverified contracts are clearly flagged |
| 3.4.2 | AA | Impermanent loss and liquidation risks are explained in plain language |
| 3.4.3 | AAA | Risk assessments are provided in multiple formats |

---

### Principle 4: Robust

#### 4.1 Assistive Technology Compatibility
Web3 interfaces must work with screen readers, switches, and voice control.

| SC | Level | Requirement |
|----|-------|-------------|
| 4.1.1 | A | Wallet modals use proper ARIA roles |
| 4.1.2 | A | Dynamic balance updates are announced appropriately |
| 4.1.3 | AA | Token lists use accessible table markup |
| 4.1.4 | AAA | Real-time price feeds have configurable announcement frequency |

#### 4.2 Alternative Access Methods
Users must be able to interact through multiple means.

| SC | Level | Requirement |
|----|-------|-------------|
| 4.2.1 | AA | CLI alternatives exist for critical operations |
| 4.2.2 | AA | API access doesn't require visual CAPTCHA |
| 4.2.3 | AAA | Voice-based transaction initiation is supported |

---

## Techniques & Patterns

### Address Display Patterns

```tsx
// Inaccessible: a raw hex string is read out character by character
<span>0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb0</span>

// Accessible: AddressDisplay from components/ truncates visually,
// reads the address to screen readers in 4-character chunks,
// and announces when it is copied
<AddressDisplay
  address="0x742d35Cc6634C0532925a3b844Bc9e7595f0bEb0"
  ensName="vitalik.eth"
  showCopyButton
/>
```

### Transaction Confirmation Pattern

```tsx
// TransactionSummary from components/ labels the transaction type,
// states the outcome in plain language and lists warnings by severity
<TransactionSummary
  type="swap"
  from={{ amount: '1.5', symbol: 'ETH' }}
  to={{ amount: '2847', symbol: 'USDC' }}
  gas={{ estimateUsd: '3.42', estimateNative: '0.0012', nativeSymbol: 'ETH' }}
  warnings={[
    { id: 'price', severity: 'info', message: 'Price may change between now and confirmation.' },
  ]}
  onConfirm={confirm}
  onReject={reject}
/>
```

### Time Extension Pattern

```tsx
// Timer from components/ announces the remaining time, warns before it
// runs out and can offer an extension
<Timer
  endTime={auctionEnd}
  warningThreshold={30}
  extensionAvailable
  onRequestExtension={handleExtension}
  onExpire={handleExpire}
/>
```

---

## Testing Checklist

### Level A Compliance

- [ ] All addresses have text alternatives
- [ ] Transaction types are clearly labeled  
- [ ] Token amounts are screen-reader friendly
- [ ] Wallet connection is keyboard accessible
- [ ] Sign/reject buttons are focusable
- [ ] Plain language accompanies technical data
- [ ] Address validation prevents cross-chain errors

### Level AA Compliance

- [ ] Gas estimates have text descriptions
- [ ] QR codes have keyboard alternatives
- [ ] Time limits can be adjusted
- [ ] Jargon terms have accessible definitions
- [ ] Token approvals explain permissions
- [ ] Simulation failures block submission
- [ ] Screen reader compatibility verified

### Level AAA Compliance

- [ ] Users can set preferred display formats
- [ ] Voice-controlled wallet connection works
- [ ] Hardware wallet flows are screen reader accessible
- [ ] Complexity levels are adjustable
- [ ] Risk assessments in multiple formats
- [ ] CLI alternatives for critical operations

---

## Implementation Resources

### Libraries & Tools

| Tool | Description | Location |
|------|-------------|----------|
| `w3ag-audit` | Audit CLI for React and TypeScript code. Published on npm (version 0.1.0): `npx w3ag-audit ./src`. | [`tools/audit/`](tools/audit) |
| `@w3ag/react` | React components that follow W3AG: `AddressDisplay`, `TransactionSummary`, `WalletModal`, `RiskWarning`, `TokenSelector`, `PriceChange`, `Timer`, `TokenApprovalDialog`, `NetworkSwitcher`, `GasEstimator`. Not published to npm yet: use it from a clone of this repository. | [`components/`](components) |
| `@w3ag/wagmi` | Accessible wagmi hooks and components. Planned. See the [React + wagmi guide](guides/react-wagmi.md) for the patterns it will package. | not built yet |

### Framework Guides

- [React + wagmi Implementation Guide](./guides/react-wagmi.md)
- Next.js DeFi Dashboard Guide: planned
- Vue + ethers.js Guide: planned

---

## Contributing

We welcome contributions from accessibility experts, Web3 developers, and users with disabilities.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Priority Areas

1. **Success criteria refinement**: Help us define measurable, testable criteria
2. **Technique documentation**: Share accessible implementation patterns
3. **Testing tools**: Build automated compliance checkers
4. **Translations**: Make W3AG available in more languages
5. **User research**: Help us understand real accessibility barriers in Web3

---

## Acknowledgments

W3AG builds on the foundational work of:

- [W3C Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [A11y Project](https://www.a11yproject.com/)

---

## FAQ

### What is W3AG?

W3AG (Web3 Accessibility Guidelines) is a set of accessibility guidelines for wallet, transaction and DeFi interfaces, structured like WCAG: 4 principles (Perceivable, Operable, Understandable, Robust), 14 guidelines and 57 success criteria, each at level A, AA or AAA.

### How is W3AG different from WCAG?

WCAG covers web content in general. W3AG adds criteria for things WCAG does not name: hex addresses and checksums, transaction type and outcome clarity, token approvals, gas estimates, network switching, signing time limits and risk communication. W3AG builds on WCAG and does not replace it. See the [guidelines index](guidelines/INDEX.md).

### How do I check my dapp for accessibility problems?

Run `npx w3ag-audit ./src`. It scans `.tsx`, `.jsx`, `.ts` and `.js` files with 21 pattern rules (for example raw addresses, icon-only buttons without `aria-label`, `<div onClick>`, color-only profit and loss, `sendTransaction` inside `useEffect`) and exits `1` on Level A violations, so it can gate CI. It is a regex-based first pass, not a replacement for testing with a screen reader and keyboard. See the [limitations](tools/audit/README.md#limitations).

### Is the audit tool on npm?

Yes. `w3ag-audit` 0.1.0 is on npm and runs with `npx w3ag-audit <path>`. The React components (`@w3ag/react`) are not published yet.

### How should a wallet address be shown to a screen reader?

Give it a text alternative (an ENS name or label, or a truncated form with the full address available), and let assistive technology read it in short chunks instead of one 42-character string. This is success criteria 1.1.1 to 1.1.3. The `AddressDisplay` component in [`components/`](components) implements it. See [`techniques/address-display.md`](techniques/address-display.md).

### What conformance levels does W3AG define?

Level A removes the most severe barriers, Level AA is the recommended baseline, and Level AAA is enhanced accessibility. The audit tool reports violations per level and fails only on Level A.

### Can I query W3AG from an AI assistant?

There is a hosted MCP server with two tools, `get_w3ag_overview` and `get_guideline`, described in [Live HTTP Deployment](#live-http-deployment) below. The repository also ships a Claude Code plugin, `w3ag-audit`, in [`plugins/w3ag-audit/`](plugins/w3ag-audit).

### What license is this under?

All rights reserved. The [LICENSE](LICENSE) file does not grant use, copying or redistribution without the copyright owner's permission.

## License

All rights reserved. See [LICENSE](LICENSE).

## Live HTTP Deployment

**W3AG: Web3 Accessibility Guidelines** is deployed and accessible over HTTP via [MCP Streamable HTTP](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#streamable-http) transport, no local installation required.

**Endpoint:**
```
https://modelcontextprotocol.name/mcp/w3ag
```

### Connect from any MCP Client

Add to your MCP client configuration (Claude Desktop, Cursor, SperaxOS, etc.):

```json
{
  "mcpServers": {
    "w3ag": {
      "type": "http",
      "url": "https://modelcontextprotocol.name/mcp/w3ag"
    }
  }
}
```

### Available Tools (2)

| Tool | Description |
|------|-------------|
| `get_w3ag_overview` | W3AG standard overview |
| `get_guideline` | Get specific guideline |

### Example Requests

**W3AG standard overview:**
```bash
curl -X POST https://modelcontextprotocol.name/mcp/w3ag \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_w3ag_overview","arguments":{}}}'
```

**Get specific guideline:**
```bash
curl -X POST https://modelcontextprotocol.name/mcp/w3ag \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_guideline","arguments":{"topic":"wallet"}}}'
```

### List All Tools

```bash
curl -X POST https://modelcontextprotocol.name/mcp/w3ag \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

### Also Available On

- **[SperaxOS](https://github.com/nirholas/SperaxOS)** - source for the MCP marketplace. The hosted marketplace is offline while hosting is being migrated.
- **All 27 MCP servers**: See the full catalog at [modelcontextprotocol.name](https://modelcontextprotocol.name)

> Powered by [modelcontextprotocol.name](https://modelcontextprotocol.name): the open MCP HTTP gateway

## Documentation

Full documentation site: **https://nirholas.github.io/w3ag/**

- [Getting started](docs/getting-started.md) covers install and first run.
- [Examples](docs/examples.md) has copy-paste snippets.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/w3ag&type=Date)](https://www.star-history.com/#nirholas/w3ag&Date)

<!-- three.ws:growth -->
## Support the project

If w3ag saves you time, **[star it on GitHub](https://github.com/nirholas/w3ag)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=w3ag%3A%20Web3%20Accessibility%20Guidelines%20(W3AG)%20is%20the%20first%20open%20standard%20for%20making%20blockchain%2C%20DeFi%2C%20and&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fw3ag) · [Share on Bluesky](https://bsky.app/intent/compose?text=w3ag%3A%20Web3%20Accessibility%20Guidelines%20(W3AG)%20is%20the%20first%20open%20standard%20for%20making%20blockchain%2C%20DeFi%2C%20and%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fw3ag) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fw3ag) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fw3ag&t=w3ag%3A%20Web3%20Accessibility%20Guidelines%20(W3AG)%20is%20the%20first%20open%20standard%20for%20making%20blockchain%2C%20DeFi%2C%20and) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fw3ag&title=w3ag%3A%20Web3%20Accessibility%20Guidelines%20(W3AG)%20is%20the%20first%20open%20standard%20for%20making%20blockchain%2C%20DeFi%2C%20and)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/w3ag` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/w3ag/issues) or [start a discussion](https://github.com/nirholas/w3ag/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/w3ag)](https://github.com/nirholas/w3ag/graphs/contributors)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
