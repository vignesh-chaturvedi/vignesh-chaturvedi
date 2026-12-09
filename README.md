# Vignesh Chaturvedi

Rust and TypeScript engineer building on Solana and Hyperliquid. I build infrastructure that proves its own work: spending limits that hold on-chain, data streams that check they missed nothing, and market risk grades that show the numbers behind them.

[@vitwts on X](https://x.com/vitwts) · [Superteam Agentic Engineering Grant](https://superteam.fun/earn/grants/agentic-engineering) for BudgetRail · [2nd place in Solami’s live Solana data track](https://superteam.fun/earn/listing/build-something-live-on-solana-data) for Gapless · 49 merged upstream pull requests in projects including Agave, NautilusTrader, rust-lang/libc and Supabase

## Projects

- **[Relayscope](https://github.com/vignesh-chaturvedi/relayscope)**: a real-time tracker for the Donation Relay program on Solana, in Rust. It follows every donation from donor to payout, checks that every epoch balances, and powers a live OBS overlay and signed webhooks. It has checked more than 49,000 paid epochs on mainnet with 0 failures. [45-second demo](https://vignesh-chaturvedi.github.io/relayscope/)
- **[BudgetRail](https://github.com/vignesh-chaturvedi/BudgetRail)**: capped, expiring and instantly revocable USDC spending for AI agents that pay over x402 on Solana. Built on the native Subscriptions Program, with no custom on-chain program. Awarded a Superteam Agentic Engineering Grant. [Live demo](https://budgetrail.onrender.com)
- **[Gapless](https://github.com/vignesh-chaturvedi/gapless)**: exactly-once Yellowstone gRPC for Solana, in Rust. When the stream drops, it resumes at the right slot, removes duplicates and checks the recovered window against RPC. In a live mainnet outage it replayed a 56-slot gap and verified 2,668 of 2,668 transactions. Gapless placed **2nd out of 83 submissions** and won **1,000 USDG** in Solami’s “Build something live on Solana data” hackathon track. [Superteam Earn results](https://superteam.fun/earn/listing/build-something-live-on-solana-data) · [3-minute demo](https://youtu.be/KY3xxI0dZF0)
- **[Telltale](https://github.com/vignesh-chaturvedi/telltale)**: live safety grades for every Hyperliquid perp market, core and HIP-3, with alerts for the conditions behind past losses. Running at [telltale.markets](https://telltale.markets) since September 30, 2026.
- **[hyperkeeper](https://github.com/vignesh-chaturvedi/hyperkeeper)**: operations for Hyperliquid HIP-3 and HIP-4 deployers, in Rust: oracle updates with failover, and outcome settlement. In a shadow run it predicted 1,863 of 1,866 mainnet HIP-4 settlements.
- **[LaunchRig](https://github.com/vignesh-chaturvedi/launchrig)**: a release test rig for Solana Mobile apps on a physical Android phone. It tests wallet rejection, stale authorization and recovery after the app is killed. [Site](https://launchrig.vercel.app)
- **[First Bite](https://github.com/vignesh-chaturvedi/first-bite)**: sponsored onboarding on Cookie Chain. A sponsor covers a newcomer's first `.cook` name and network fee through a capped, wallet-bound invite.
- **[Zero to HYPE](https://github.com/vignesh-chaturvedi/zerotohype)**: a free, open-source roadmap for building on Hyperliquid, with labs that run against the live API. [zerotohype.xyz](https://zerotohype.xyz)

Agent safety: [Divergence](https://github.com/vignesh-chaturvedi/divergence) finds the gap between what an MCP server claims and what it can do. [Convergence](https://github.com/vignesh-chaturvedi/convergence) runs agent tools under Landlock and seccomp policies. [TRACE](https://github.com/vignesh-chaturvedi/trace) is a coding-agent runtime where every run can be measured and replayed.

## Merged upstream

<a href="https://github.com/rayfish/rayfish/pull/236">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="./assets/rayfish-patch-mobile-dark.png">
    <source media="(max-width: 600px)" srcset="./assets/rayfish-patch-mobile-light.png">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/rayfish-patch-dark.png">
    <img src="./assets/rayfish-patch-light.png" width="720" alt="Rayfish pull request #236, merged. Evicting the oldest incomplete packet kept later packets moving. In the PR simulation at 1% fragment loss, delivery rose from 16.9% to 98.0%.">
  </picture>
</a>

<details>
<summary>Rayfish #236 in detail</summary>

**Failure.** Incomplete packets could fill the reassembly table and block later packets.

**Fix.** When the reassembly budget fills up, evict the oldest incomplete packet from the same connection to make room for a new one.

**Result.** At 1% fragment loss in the PR's simulation, packet delivery rose from 16.9% to 98.0%. [Read the merged PR and test results](https://github.com/rayfish/rayfish/pull/236).

</details>

| Project | Merged | Highlights |
| --- | ---: | --- |
| [Agave](https://github.com/anza-xyz/agave/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 1 | [#16695](https://github.com/anza-xyz/agave/pull/16695): `ledger-tool program run` works again after an argument-handling fix |
| [NautilusTrader](https://github.com/nautechsystems/nautilus_trader/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 1 | [#5266](https://github.com/nautechsystems/nautilus_trader/pull/5266): correct price and size precision for Hyperliquid outcome markets |
| [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 1 | [#4921](https://github.com/openvinotoolkit/openvino.genai/pull/4921) adds an explicit `<functional>` include for Whisper’s feature-extraction workers |
| [hypersdk](https://github.com/infinitefield/hypersdk/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) (Hyperliquid Rust SDK) | 8 | [#96](https://github.com/infinitefield/hypersdk/pull/96): HIP-3 DEX deployer commands. [#95](https://github.com/infinitefield/hypersdk/pull/95): native trailing stops |
| [Rayfish](https://github.com/rayfish/rayfish/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 9 | [#236](https://github.com/rayfish/rayfish/pull/236) above. [#238](https://github.com/rayfish/rayfish/pull/238): keep forwarding after an unreadable TUN packet |
| [cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 8 | Eight new lints, such as [#1795](https://github.com/obi1kenobi/cargo-semver-checks/pull/1795) `sealed_trait_method_added` and [#1808](https://github.com/obi1kenobi/cargo-semver-checks/pull/1808) `sealed_trait_associated_type_added` |
| [rust-lang/libc](https://github.com/rust-lang/libc/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 4 | [#5670](https://github.com/rust-lang/libc/pull/5670): skip `getexecpath` on OpenBSD below 8.0 |
| [yawc](https://github.com/infinitefield/yawc/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 2 | [#64](https://github.com/infinitefield/yawc/pull/64): answer the first permessage-deflate offer the server can honor |
| [Supabase Storage](https://github.com/supabase/storage/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 2 | [#1623](https://github.com/supabase/storage/pull/1623): paginate S3 ListBuckets results |
| [OpenStreetMap](https://github.com/openstreetmap/openstreetmap-website/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 6 | [#7533](https://github.com/openstreetmap/openstreetmap-website/pull/7533): stop destroying GPS traces while they import |
| [HoloViz Lumen](https://github.com/holoviz/lumen/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 4 | [#2145](https://github.com/holoviz/lumen/pull/2145): flag placeholder numbers only outside a column's value range |
| [HoloViz Panel](https://github.com/holoviz/panel/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 2 | [#8784](https://github.com/holoviz/panel/pull/8784): configure the Pyodide CDN with `PANEL_PYODIDE_CDN_ROOT` |
| [agent-router](https://github.com/theagentrouter/agent-router/pulls?q=is%3Apr+is%3Amerged+author%3Avignesh-chaturvedi) | 1 | [#2664](https://github.com/theagentrouter/agent-router/pull/2664): charge per-tenant token cost for Distinct bucket rules |
