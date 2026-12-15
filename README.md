<img width="1200" alt="Labs" src="https://user-images.githubusercontent.com/99700157/213291931-5a822628-5b8a-4768-980d-65f324985d32.png">

<p>
 <h3 align="center">Chainstack is the leading suite of services connecting developers with Web3 infrastructure</h3>
</p>

<p align="center">
  • <a target="_blank" href="https://chainstack.com/?utm_source=github&utm_medium=referral&utm_campaign=elysium-sandwich-report">Homepage</a> •
  <a target="_blank" href="https://chainstack.com/protocols/?utm_source=github&utm_medium=referral&utm_campaign=elysium-sandwich-report">Supported protocols</a> •
  <a target="_blank" href="https://chainstack.com/blog/?utm_source=github&utm_medium=referral&utm_campaign=elysium-sandwich-report">Chainstack blog</a> •
  <a target="_blank" href="https://docs.chainstack.com/reference/blockchain-apis?utm_source=github&utm_medium=referral&utm_campaign=elysium-sandwich-report">Blockchain API reference</a> • <br>
  • <a target="_blank" href="https://console.chainstack.com/sign-up?utm_source=github&utm_medium=referral&utm_campaign=elysium-sandwich-report">Start for free</a> •
</p>

# Sandwich attacks on Elysium

[Elysium](https://elysium.kinetiq.xyz/docs/what-is-elysium) is an Arbitrum Nitro chain that settles to HyperEVM. It
opened as a private mainnet with early-access trading and went public on Nov 9, 2026. Bots
[sandwiched](https://ethereum.org/en/developers/docs/mev/#mev-examples-sandwich-trading) thousands of trades, almost
all before the public launch. This repository measures who did it and what the victims lost, from chain data alone.
The data covers every block up to Nov 12, 2026 at 23:59 UTC, and the report is not updated after that.

**Read the report:** [chainstacklabs.github.io/elysium-sandwich-report](https://chainstacklabs.github.io/elysium-sandwich-report/)

## What's here

- [`docs/index.html`](docs/index.html) — the report: findings, operators, victims, targets and method
- [`data/sandwiches.csv`](data/sandwiches.csv) — every sandwich, one row each, with transactions, operator, loss and
  profit
- [`sandwiches/`](sandwiches) — the Python package that builds both from chain data

## Run

Needs Python 3.12+, [uv](https://docs.astral.sh/uv/), an Elysium mainnet archive endpoint with `debug_*` and
`eth_simulateV1` methods and a HyperEVM endpoint with full log history.

```bash
export ELYSIUM_RPC_URL=https://...
export HYPEREVM_RPC_URL=https://...
uv run python -m sandwiches
```

The first run starts at block 1, makes about 7,000 batched requests and takes about 40 minutes. Later runs fetch only
new blocks; the cache lives in `cache/`. To rebuild the report and the CSV from the cache alone:

```bash
uv run python -m sandwiches report
```

## License

[Apache 2.0](LICENSE)
