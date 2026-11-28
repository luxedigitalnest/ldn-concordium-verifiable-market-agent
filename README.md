# LDN Verifiable Market Agent — Concordium Trusted Agents Hackathon

**Status verified November 28, 2026: owned agent #1557 registered on Concordium TESTNET; existing verifier prototype is live, but its own Agent Card integrity verification currently fails due to a hash mismatch. No end-to-end issuer-owned trust gate success is claimed.**

## Actual on-chain registration

- **Agent:** #1557, `active`, `native`, marked **Verified by Concordium** in the official Testnet Agent Registry dashboard.
- **Owner:** `4Lmk7VdbMib5aqnKVEHY1yHr8GsJA4ADVjacG48xSbP3QK6x9i`
- **Contract:** #12802.
- **Registration transaction:** [CCDExplorer testnet receipt](https://ccdexplorer.io/testnet/transaction/928831783019c62b2b1b9401b576395888ad21e58aee7b0a70e9c47bc8541d54).
- **Agent Card URL recorded in registry:** https://luxedigitalnest.github.io/ldn-concordium-verifiable-market-agent/.well-known/agent-card.json
- **On-chain/indexed metadata SHA-256:** `f78e1f7014d29fd8fc7f9b4df598854789307c2bf2d3fbd02322de4cc19f0181`.
- **Updated card v0.2.0** (commit `4ab67d8b5e75f0beff92089e6e8448deb062e9ea`): independently fetched with cache-busting, HTTP 200, 3,240 bytes, SHA-256 `1995dc26d4141d9c4539d9f357e00701f086e852eaf13bcd3a4cfefc82911dc9`. The official badge checker confirms extension conformance, ownership and contract references, but returns `badge_valid: false` because the on-chain hash has not yet been updated. Cached clients may still see v0.1.0; revalidate before trusting. [Official testnet badge check](https://agent-registry-mcp.concordium.com/v1/check-badge/JyP9UHQntwxQSpJ8qQdmJ?network=testnet).
- **CRITICAL MISMATCH:** these hashes are different. The current hosted card is **not** proven bound to the registry commitment. Do **not** display it as integrity verified or claim a successful issuer-owned positive demo until the registration metadata is legitimately reconciled on-chain. Changing website text alone will not solve the commitment mismatch. Registration itself remains confirmed.
- Earlier positive verifier tests used an independently owned third-party agent #1375, not #1557.
- No payment, x402, autonomous trading or prize has been demonstrated/awarded.

## Live read-only verifier

[Launch public demo](https://luxedigitalnest.github.io/ldn-concordium-verifiable-market-agent/). The verifier checks active registry status, freshness and raw Agent Card hash, and gates a dated historical market report. A hash failure must fail closed.

## Known next steps

1. The official build-set-agent-uri endpoint has generated a `CIS-8004.setAgentURI` payload for the new hash on testnet contract 12802.0. Submit through a supported owner-authorized signing flow; then verify the receipt and official badge checker. No duplicate registration is needed. The dashboard currently exposes no metadata-edit control.
2. Run an owned #1557 positive test **only after** the metadata bytes/hashes reconcile; preserve negative tests.
3. Produce an original playable <=3-minute demonstration that transparently shows confirmed registration and current limitations.
4. Submit the existing Encode Club project by **December 9, 2026, 23:59 UTC** with public code, demo video, testnet receipt and candid limitations.

---
## Reproduction

Node.js 22+; no API keys, tokens, wallet connection, private data or paid infrastructure:

```bash
git clone https://github.com/luxedigitalnest/ldn-concordium-verifiable-market-agent
cd ldn-concordium-verifiable-market-agent
npm test
```

Public HTTP(S) data sources: `GET https://agent-registry-indexer.concordium.com/status` and `/agents/{token}?network=testnet` plus the exact hosted Agent Card. The UI uses no-wallet, no-payments read-only `fetch`.

## Registration history and current integrity issue

Previously linked Mainnet credentials were replaced by the Testnet registration described above. This registration is verified; the **card hash mismatch remains unresolved**.

## Safety and limits

The Concordium indexer is a third-party chain-derived trust service, not direct proof validation by a node in this browser. Its reported freshness check is an additional dependency and does not certify the human's identity or the financial accuracy of reports. We do not send transactions or collect wallet keys, credentials, account secrets or passcodes. No prize, grant or judging acceptance is implied.

Original code and documentation released under Apache-2.0. See LICENSE.

## Official references

- [Concordium Agent Registry user guide](https://docs.concordium.com/en/mainnet/how-to/integrations/agent-registry.html)
- [Agent Card technical format](https://docs.concordium.com/en/mainnet/technical-reference/agent-registry/agent-card.html)
- [Concordium badge and two-pass registration](https://docs.concordium.com/en/mainnet/technical-reference/agent-registry/concordium-badge.html)
- [Wallet for Web network selection](https://docs.concordium.com/en/mainnet/docs/browser-wallet/setup-browser-wallet.html)
