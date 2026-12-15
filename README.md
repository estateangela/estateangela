<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=F72585&center=true&vCenter=true&width=650&lines=%E2%9A%A1%20SYSTEM%20ONLINE;QA%20Automation%20Engineer;Crypto%20exchange%20QA;CI%2FCD%2C%20staged%20and%20gated;Rust%20%C2%B7%20npm%20%C2%B7%20Go%2C%20one%20core;%22no%20record%22%20%E2%89%A0%20safe;Tools%2C%20shipped" alt="banner"/>

[![rn-route-audit](https://img.shields.io/badge/Marketplace-rn--route--audit-blue?style=flat-square&logo=github)](https://github.com/marketplace/actions/react-navigation-route-audit)
[![i18n-key-audit](https://img.shields.io/badge/Marketplace-i18n--key--audit-7952b3?style=flat-square&logo=github)](https://github.com/marketplace/actions/i18n-key-audit)
[![deploy-and-verify](https://img.shields.io/badge/Marketplace-deploy--and--verify-2ea44f?style=flat-square&logo=github)](https://github.com/marketplace/actions/deploy-and-verify)
[![Address Lens](https://img.shields.io/badge/Live-Address%20Lens-F72585?style=flat-square&logo=render&logoColor=white)](https://address-lens.onrender.com)
[![onchain-qa](https://img.shields.io/npm/v/onchain-qa?style=flat-square&logo=npm&label=npm%20onchain-qa&color=CB3837)](https://www.npmjs.com/package/onchain-qa)
[![Portfolio](https://img.shields.io/badge/Portfolio-estateangela.github.io-F72585?style=flat-square&logo=githubpages&logoColor=white)](https://estateangela.github.io/portfolio/)
[![Email](https://img.shields.io/badge/Email-estateangela%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:estateangela@gmail.com)

</div>

---

### ⚡ `> whoami`
QA automation engineer by day — I turn flaky manual checks into fast, repeatable tests. After dark I hack on bots, APIs & ML side-projects, and ship the tooling I wished existed at work.

### 🕶️ `> stack`
```text
TESTING/QA  ▸ Robot Framework · Behave(BDD) · pytest · Appium/Selenium · Allure
            ▸ known-answer black-box testing · golden vectors · cross-language parity
DATABASE    ▸ PostgreSQL · SQL · test data setup & teardown
BACKEND     ▸ Go · Python · Rust · httpx · REST · Supabase
CI/CD       ▸ GitHub Actions · Docker · GHCR · Render · Neon · release-please · Dependabot · npm provenance · WASM builds
DATA/ML     ▸ pandas · scikit-learn · XGBoost
DOMAIN      ▸ crypto exchange — custody, deposits/withdrawals, KYC, Travel Rule
            ▸ KYT · sanctions screening (OFAC) · blockchain analytics
WORKING     ▸ spec review · cross-team QA ↔ design ↔ backend · release sign-off
```

### 🤖 `> projects`
- 🔍 **[Address Lens](https://github.com/Jest-Test-Team/address-lens)** — [live demo](https://address-lens.onrender.com)
  <br><sub>Paste a wallet address: it detects the chain, then checks GoPlus, the official OFAC sanctions list and Chainabuse side by side. There is no "safe", only "no record", and every card says what its source doesn't cover; a mistyped address is never sent anywhere. Each source is rated by a benchmark built on onchain-qa, with inputs whose right answers are known: GoPlus flags 30 of 30 OFAC-sanctioned Ethereum addresses but 0 of 29 on TRON, and refused none of 28 addresses that don't exist, answering them like real, clean ones. Every card shows its rating and the evidence; the benchmark is a command, rerun as the data changes.</sub>

- 🔗 **[onchain-qa](https://github.com/Jest-Test-Team/onchain-qa)** — on [npm](https://www.npmjs.com/package/onchain-qa) · [crates.io](https://crates.io/crates/onchain-qa) · [Go](https://pkg.go.dev/github.com/Jest-Test-Team/onchain-qa/go)
  <br><sub>KYT tools gate real money, yet they're black boxes, so they have to be tested from outside with inputs whose right answers are known in advance. This CLI generates those inputs (bad checksums, wrong prefixes, EVM-format addresses), says which chain an address is on (TRON, EVM, Bitcoin, Solana) and why a typo is a typo, checks exported ledgers' running balances, and ships a 13-case KYT test oracle. One Rust core compiled to WASM, published as a Rust crate, an npm package and a Go module with byte-identical output; Address Lens detects chains with it and benchmarks its sources with its generated inputs. Method and findings: [onchain-analytics-qa-kit](https://github.com/estateangela/onchain-analytics-qa-kit).</sub>

- 🛡️ **[geo-velocity-guard](https://github.com/estateangela/geo-velocity-guard)** — [live demo](https://geo-velocity-guard.onrender.com)
  <br><sub>A Go risk rule (3 countries in 12h → gray list) wrapped in the pipeline I'd want around it in production: race-checked unit tests, row-locking tests against real Postgres, a container smoke test, then one image promoted from staging to production behind a manual approval. Real deploys caught what tests couldn't — on two hosting platforms every user resolved to the proxy's IP, so the rule could never fire.</sub>

- ✅ **[deploy-and-verify](https://github.com/estateangela/deploy-and-verify-action)** — published on the [GitHub Marketplace](https://github.com/marketplace/actions/deploy-and-verify)
  <br><sub>Deploy hooks return when a deploy is <i>queued</i>, so the smoke test right after often hits the old version and proves nothing. This action triggers the deploy with the exact image CI tested, then waits until the service itself reports the new commit. Extracted from geo-velocity-guard; it and Address Lens both deploy through it.</sub>

- 🗺️ **[rn-route-audit](https://github.com/estateangela/rn-route-audit)** — published on the [GitHub Marketplace](https://github.com/marketplace/actions/react-navigation-route-audit)
  <br><sub>One shared name per screen, so designers, devs and QA stop describing screens to each other. Maps React Navigation routes to the screens that render them, and finds a route from text someone read on screen. Validated against BlueWallet, Rocket.Chat and react-navigation itself · 75 tests · zero dependencies.</sub>

- 🌐 **[i18n-key-audit](https://github.com/estateangela/i18n-key-audit)** — published on the [GitHub Marketplace](https://github.com/marketplace/actions/i18n-key-audit)
  <br><sub>Finds the translation problems that never fail a build: a key used in code that no locale defines, so the user reads the raw key, and keys one locale has that another is missing. Designed by measuring three real projects first — every non-base locale in all three was incomplete.</sub>

### ⚙️ `> how i build`
I ship tools with AI coding agents — an internal QA script became a
published GitHub Action in a day. The agent types; I decide what ships.
Services I run ship the way I test at work: CI, staging, a smoke test, then my approval.

---

<div align="center">

![streak](https://streak-stats.demolab.com/?user=estateangela&theme=synthwave&hide_border=true&stroke=f72585&ring=4cc9f0&fire=f72585)

<sub>◤ estateangela/estateangela · this README renders on my profile ◢</sub>

</div>
