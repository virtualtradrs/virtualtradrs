# Virtual Traders

**Consulting and open-source work in algorithmic trading, cybersecurity and AI systems.**

Virtual Traders is a technology consultancy working at the intersection of trading systems, security
and applied AI. The same team publishes the open-source datasets, tooling and learning material that
it builds for that work, so everything below can be read, run and checked rather than taken on trust.

🌐 Website: **[virtualtradrs.github.io](https://virtualtradrs.github.io/)**

---

## What we do

From [our website](https://virtualtradrs.github.io/), the services we offer:

| Service | What it covers |
| --- | --- |
| **Quantum-AI consulting** | Advanced trading optimisation and next-generation algorithm development for competitive markets. |
| **Cybersecurity** | Threat protection and security audits to safeguard digital assets. |
| **IT consulting** | Technology planning that aligns infrastructure with business goals. |
| **SaaS development** | Cloud-based software built for performance and user experience. |
| **Business analytics** | Turning data into actionable insight for growth and market research. |
| **Network & recovery** | Network support with backup and disaster-recovery systems. |

## What we build in the open

Two threads run through the repositories here: **trading systems you can reproduce**, and **security
knowledge you can actually follow**.

### Flagship: [global-btc-nodes](https://github.com/virtualtradrs/global-btc-nodes)

A Bitcoin node & market data toolkit for AI algorithmic trading — Python, MIT licensed.

- A **scheduled GitHub Actions job fetches real data every day**: Bitcoin network telemetry
  (mempool congestion, recommended fees, chain-tip height from `mempool.space`, plus the reachable-node
  census from `bitnodes.io`) and daily BTC-USD OHLCV candles from Kraken, with Coinbase Exchange as a
  fallback. Everything is validated before it is written, and the dataset is committed to the repo, so
  every result is reproducible against the exact data revision it came from.
- It ships a **measured baseline** rather than a story: a long-only SMA 20/100 crossover against
  buy-and-hold, net of fees and slippage, with no look-ahead. The honest reading of it is that both
  strategies lost money over that window — the rule lost less than holding.
- CI re-checks the repository on every push, including whether every number quoted in the docs still
  agrees with the committed data.

It started life as the *Global BTC Nodes Dashboard*, which still runs at
[global-btc-nodes.preview.emergentagent.com](https://global-btc-nodes.preview.emergentagent.com/).

### Learning roadmaps

Curated, link-checked paths — what to learn, in what order, from primary sources:

- [build-your-own-trading-bot](https://github.com/virtualtradrs/build-your-own-trading-bot) — building an
  algorithmic trading bot from zero to paper trading, in eight stages.
- [cybersecurity-roadmap](https://github.com/virtualtradrs/cybersecurity-roadmap) — a step-by-step path
  into security roles.
- [cybersecurity-skills](https://github.com/virtualtradrs/cybersecurity-skills) — what each core security
  skill actually requires.
- [ethical-hacking-roadmap](https://github.com/virtualtradrs/ethical-hacking-roadmap) — learning ethical
  hacking the legal way, through to responsible disclosure.

Repositories still being written out: `red-team-tools`, `bug-bounty-university`, `cyber-payloads`,
`ai-penetration-testing`. They hold a placeholder README today; we would rather label them that way than
describe work that does not exist yet.

---

## Get in touch

- **Email:** [virtualtradrs@gmail.com](mailto:virtualtradrs@gmail.com)
- **Website:** [virtualtradrs.github.io](https://virtualtradrs.github.io/)
- **GitHub:** open an [issue](https://github.com/virtualtradrs/global-btc-nodes/issues) on the relevant
  repository for bugs, questions or contributions — that is the fastest route for anything code-related.

If a project here saved you time, a ⭐ on the repository helps other people find it.
