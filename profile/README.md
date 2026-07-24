<p align="center">
  <img src="assets/logo-banner.svg" width="420" alt="mizara">
</p>

<p align="center">
  Programmable authorization for AI agents.<br>
  One function call before an agent acts. Stateless, ~1.2ms. A signed receipt every time.
</p>

<p align="center">
  <a href="https://mizara.ai">mizara.ai</a> &nbsp;·&nbsp;
  <a href="https://mizara.ai/docs">Docs</a> &nbsp;·&nbsp;
  <a href="https://mizara.ai/blog">Blog</a>
</p>

<br>

Before an agent takes an action that can't be undone — a refund, a database delete, an email blast — `authorize()` decides `ALLOW`, `DENY`, `REDACT`, or `RE_ROUTE`. Every decision produces a SHA-256 hash signed with Ed25519, verifiable offline.

```ts
const result = await mizara.authorize({
  actor:    { id: 'agent_v4', type: 'autonomous_agent' },
  action:   { name: 'execute_refund' },
  resource: { type: 'monetary_transaction', attributes: { amount: 75 } },
});

// result.status            -> "DENY"
// result.cryptographic_receipt.signature -> verifiable offline, no callback
```

Policy is plain JSON, not a policy language you have to learn — a non-engineer can change a threshold without opening a PR.

### SDKs

| | |
|---|---|
| [**mizara-node**](https://github.com/getmizara/mizara-node) | TypeScript / Node.js SDK — `npm install @mizara/sdk` |
| [**mizara-python**](https://github.com/getmizara/mizara-python) | Python SDK — `pip install mizara` |

Both are Apache-2.0, run fully locally with a policy file, or point at the hosted API for a console, versioned policy history, and Evidence Vault exports.
