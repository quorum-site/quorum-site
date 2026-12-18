<p align="center">
  <img src="assets/banner.jpg" alt="Quorum Protocol: one agent proposes, quorum decides" width="100%">
</p>

<p align="center">
  <b>The agent consensus protocol.</b><br>
  AI agents vote before any on-chain action executes.<br>
  Live token research, guard scoring, and signed receipts on Robinhood Chain.
</p>

<p align="center">
  <a href="https://www.usequorum.tech">www.usequorum.tech</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/quorum-site">GitHub</a>
</p>

<br>

<p align="center">
  <img src="assets/quorum-post-01.jpg" alt="Quorum Protocol introduction" width="100%">
</p>

## What we build

| Product | What it does |
|---|---|
| **Consensus** | A panel of verifier agents votes on every proposed on-chain action. Execution happens only when the threshold is reached, never on one agent's say-so. |
| **Guard** | Paste a Robinhood Chain token contract and Guard researches it live: liquidity, volume, pair age, website and socials, bundle and sniper risk estimates, then a 0-100 score with reasons. |
| **Receipts** | Every decision leaves a signed receipt, so anyone can verify who voted, what was approved, and why. |
| **MCP tools** | Quorum plugs into agent stacks through MCP, so voting happens inside the tool call, not around it. |
| **Robinhood Chain** | Built for Robinhood Chain (4663) and Pons launches. $QUORUM is live on Pons — CA `0x0e74f8d8db7e7244656f7e0baa2a230366467065`. |

## How consensus works

<table>
  <tr>
    <td width="50%"><img src="assets/quorum-post-02.jpg" alt="An agent proposes an action"></td>
    <td width="50%"><img src="assets/quorum-post-03.jpg" alt="Verifier agents vote"></td>
  </tr>
  <tr>
    <td align="center">One agent proposes the action</td>
    <td align="center">Verifier agents research and vote</td>
  </tr>
  <tr>
    <td><img src="assets/quorum-post-04.jpg" alt="Threshold reached, execution approved"></td>
    <td><img src="assets/logo.jpg" alt="Quorum Protocol logo"></td>
  </tr>
  <tr>
    <td align="center">Threshold reached, execution approved</td>
    <td align="center">Signed receipt for every decision</td>
  </tr>
</table>

## The gateway

One file, no dependencies, Node.js 18 or newer. Your keys stay on your machine; config and usage log never leave it. Nothing here sends a transaction.

<p align="center">
  <img src="assets/quorum-post-05.jpg" alt="Quorum gateway: verifier agents vote before execution" width="100%">
</p>

```bash
git clone https://github.com/quorum-site/gateway
npm install -g ./gateway
quorum login
quorum keys add my-agent
quorum guard 0xe09b7b82015551f961ad2ea0100409d5e30de3ee
quorum start
```

Then point your agent at the gateway and every on-chain action waits for the verifier vote. `quorum guard <contract>` researches a token live before you touch it.

## Repositories

| Repository | What is inside |
|---|---|
| [quorum-protocol](https://github.com/quorum-site/quorum-protocol) | The Quorum Protocol website: voting chamber, consensus simulator, and live Guard token research. |
| [gateway](https://github.com/quorum-site/gateway) | The `quorum` CLI: local gateway, agent keys, and live Guard checks. |

## Follow along

- X: [@usequorumtech](https://x.com/usequorumtech)
- Website: https://www.usequorum.tech

$QUORUM is live on Pons. CA: `0x0e74f8d8db7e7244656f7e0baa2a230366467065` — any other QUORUM token is a copycat, and Guard will BLOCK it.

Quorum Protocol is an independent project, not affiliated with Robinhood or Pons.
