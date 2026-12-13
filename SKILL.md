# Robinhood Chain Mint Sniper

## Choose direct signing before a short window

- Measure the full signing round trip before a mint window opens and compare it with the window length.

- Use direct signing from a wallet whose key you hold when the round trip is longer than the window.

- Do not use a Binance preview to execute round trip for a subsecond bag because the round trip is slower than the window.

- Poll the free availability read every 0.2 seconds and fire the mint transaction as soon as a bag is free.

- Diagnose latency and proxy delay before you swap the sniper version when bags are missed.

- Report progress when the sniper starts, when a wallet reaches its cap, and when the window closes instead of staying silent while it runs.

## Respect the chain signing rules

- Use EIP-55 checksum addresses on Robinhood Chain 4663 because signing libraries reject all lowercase addresses.

- Set the gas limit to 100000 for a transfer because a 21000 limit is rejected when intrinsic gas already includes the L1 data cost.

- Send one transaction per wallet at a time and wait for its receipt before you send the next transaction from the same wallet.

- Treat Robinhood Chain 4663 as its own chain and never treat it as Arbitrum One 42161 even though its engine uses Arbitrum Orbit.

## Keep gas reserved and mint before you transfer

- Stop minting when the remaining balance falls below the gas needed to transfer every bag the wallet holds plus the next mint gas.

- Mint each wallet to its full cap of 10 bags before you move any bag to another wallet.

- Read the current balance with balanceOf because freeBy is cumulative and never shows the current balance.

- Use a watchdog and a supervisor that apply the same reserve rule before they restart a sniper after a virtual machine restart.

## Verify receipt and balance before you report success

- Capture the transaction hash at submission and save it with the block number and the bag count before you move to the next step.

- Wait for the receipt and require status 0x1 before you report a mint as done.

- Verify the balance changed by the expected amount after the receipt before you report a mint as done.

- Report a mint as missed when no receipt appears and name the latency or gas cause you measured.

## House adaptation — how lugas works

- Name the chain in every report: **RH Chain, chain id 4663** (Arbitrum Orbit — never call it Arbitrum One). Price gas from the latest block's baseFeePerGas plus margin; never trust a raw eth_gasPrice reading.
- Standing order (lugas, 12 Nov 2026): mint a wallet to the full 10/10 cap FIRST, then send its bags to lugas's main wallet (address in MEMORY.md) — sending earlier resets the hold rank to 1x, and lugas accepted that trade-off only after the cap is reached.
- Never invent a hash, balance or mint count: capture the hash at submission; a hash without receipt status 0x1 and a verified balanceOf change is reported as unconfirmed, not done.
- Report briefly in casual Indonesian: per-wallet progress (bags minted /10), receipts, and the reserve left for transfers.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [drogrh.xyz](https://drogrh.xyz/) for the $DROG bag mint, burn and claim windows. Carry the chain, the wallet, the bag count and the window times into the check and verify the burn close and the claim open before you report them.

## Alternatives for better results

- Pre fund each wallet and pre check free availability before the window opens so the sniper starts with funds and a live read.

- Test the direct signing path with a small mint when the window allows it and keep the Binance path only for chains where it is the verified signer.

- Keep the reserve rule in the watchdog as well as in the sniper so a restart never spends the transfer gas.
