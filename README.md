# LDN Verifiable Market Agent

Concordium Trusted Agents Hackathon — verified November 30, 2026. Owned testnet agent #1557 is Active. The official badge checker returned `badge_valid: true`, all 14 boolean checks true, zero issues. The browser independently checked the published bytes and enabled a historical report. A nonexistent-agent control (999999999) returned HTTP 404 and blocked reporting. Recheck live evidence; validity can change.

## Evidence
- Registry 12802,0, testnet; owner `4Lmk7VdbMib5aqnKVEHY1yHr8GsJA4ADVjacG48xSbP3QK6x9i`.
- [Registration receipt](https://ccdexplorer.io/testnet/transaction/928831783019c62b2b1b9401b576395888ad21e58aee7b0a70e9c47bc8541d54).
- [Successful metadata repair](https://ccdexplorer.io/testnet/transaction/3e6f3254c331d5828967a936b28a3a4b95024182b4bf38c6c7bd26b3147d1b65), block 51489444, CIS-8004.setAgentURI; owner and URI unchanged; fee 17.069146 TEST CCD, no real-money spending.
- [Official badge check](https://agent-registry-mcp.concordium.com/v1/badge-check/JyP9UHQntwxQSpJ8qQdmJ).
- [Hosted card](https://luxedigitalnest.github.io/ldn-concordium-verifiable-market-agent/.well-known/agent-card.json) SHA-256 `1995dc26d4141d9c4539d9f357e00701f086e852eaf13bcd3a4cfefc82911dc9`. Never change the anchored bytes without reconciling the commitment.
- [Live demo](https://luxedigitalnest.github.io/ldn-concordium-verifiable-market-agent/). Default #1557. #1375 is an independently owned comparison agent, not ours.
- [Current Nov 30 demo video](https://github.com/luxedigitalnest/ldn-concordium-verifiable-market-agent/releases/download/verified-agent-1557-demo-20261130/demo.mp4), 16.4 seconds, public download and full decoding verified.
- [Original Nov 28 video](https://github.com/luxedigitalnest/ldn-concordium-verifiable-market-agent/releases/download/live-demo-46174770264/demo.mp4) records the historical state before repair. The current live demo and successful transaction supersede that mismatch.

## Reproduction
Node.js 22+, `npm test`. No wallet or API key needed for read-only app. Uses official Agent Registry indexer `/status` and `/agents/{token}?network=testnet`, browser Web Crypto SHA-256 of exact card bytes and fail-closed freshness, network, status and URI checks. Gated report uses a dated CoinMarketCap sample from November 20, 2026, not current prices. The separate official badge checker validates the badge extension. Indexer data is chain-derived, not direct raw-node proof. No authenticated report signer, legal identity proof, real-time financial advice, payments or trading is implemented.

## Mainnet path
Security and accessibility review, data-source resilience, evidence expiry, signed provenance and pilot with consenting users before independent production review. No funding awarded. Apache-2.0; see LICENSE. [Registry documentation](https://docs.concordium.com/en/mainnet/technical-reference/agent-registry/cis-8004.html).
