# Riery

Independent builder from Indonesia. I ship small, dependency-free CLI tools for
EVM and BSC users: the checks you run before you ape, before you sign, and
before you sell.

One file when possible. Zero dependencies when possible. Every tool is tested
and verified against live contracts, with real examples in its README.

## Before you buy a token

- **[honeypot-checker](https://github.com/RieryBuild/honeypot-checker)**:
  check if a token is a honeypot before you buy. Simulates a real buy and
  sell through the V2 router inside eth_call (BSC, Ethereum, Base), measures
  the actual buy tax and sell tax, scans bytecode for owner powers, and
  prints a SAFE / CAUTION / DANGER / HONEYPOT verdict.

## Before you ape a contract

- **[proxy-upgrade-inspector](https://github.com/RieryBuild/proxy-upgrade-inspector)**:
  check if an EVM smart contract is an upgradeable proxy, and who can change
  its logic. Covers EIP-1967, UUPS, Transparent, Beacon, EIP-1167 and Diamond
  proxies, plus the pre-EIP-1967 ZeppelinOS slots most proxy detectors miss.
  USDC is upgradeable. This tool proves it.
- **[bsc-mint-lane-auditor](https://github.com/RieryBuild/bsc-mint-lane-auditor)**:
  probe a BSC contract's free mint lanes before you mint. Bytecode selector
  scan, price and supply getters, value-0 simulation, clear verdict.

## Before you sign with your wallet

- **[calldata-decoder](https://github.com/RieryBuild/calldata-decoder)**:
  decode EVM transaction calldata without an ABI before you sign. Built-in
  signatures for ERC-20/721/1155, Permit2, Uniswap V2/V3 and multicall
  (nested calls unpacked recursively), with loud warnings on unlimited
  approvals and setApprovalForAll(true).
- **[wallet-safety-sweep](https://github.com/RieryBuild/wallet-safety-sweep)**:
  read-only EVM wallet safety check. Detects EIP-7702 delegation, lists token
  balances and allowances to known spenders (Permit2, DEX routers, Seaport),
  then scores your wallet and gives a revoke fix for every finding.

## Before you sell

- **[real-exit-value](https://github.com/RieryBuild/real-exit-value)**:
  simulate selling your full bag through a Uniswap or PancakeSwap V2/V3 pool
  and compare the real exit value against the paper value, price impact and
  slippage included. V3 math verified to the wei against on-chain QuoterV2.

## Agent tooling

- **[skill-safety-checker](https://github.com/RieryBuild/skill-safety-checker)**:
  check a Muse or agent skill before you install it. Static scan for remote
  code execution, credential access, exfiltration, prompt injection and
  supply-chain risks, with a SAFE / CAUTION / DANGER verdict. Ships as a
  Muse skill plus a zero-dependency CLI.

## Everyday helpers

- **[inject-js-tool](https://github.com/RieryBuild/inject-js-tool)**: inject
  JavaScript into any website through Chrome (Puppeteer), CLI plus a friendly GUI.
- **[fcfs-countdown](https://github.com/RieryBuild/fcfs-countdown)**: countdown
  timer for FCFS mint and claim schedules, beep plus LIVE badge at zero.
- **[bnb-gas-watch](https://github.com/RieryBuild/bnb-gas-watch)**: live BSC gas
  price tracker with transaction cost estimates in BNB and IDR.
- **[wita-time](https://github.com/RieryBuild/wita-time)**: Indonesian timezone
  converter (WIB / WITA / WIT), tiny library plus CLI, zero dependencies.

## How I work

- Small first, working first, then grow
- Every README shows a real example you can run in one minute
- A good tool is one people actually use, not the most complicated one

## Stack

`JavaScript` `Node.js` `Puppeteer` `EVM` `BSC / BNB Chain` `Ethereum`

---

Indonesia (WITA, UTC+8) · X [@rieryoff](https://x.com/rieryoff) · Telegram @Riery0
