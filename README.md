# bitcoin-p2p-crawler

![tests](https://github.com/aashitashyam/bitcoin-p2p-crawler/actions/workflows/tests.yml/badge.svg)

**A small, dependency-light, responsible crawler for measuring the reachable Bitcoin peer-to-peer network.**

`btcrawl` speaks the Bitcoin wire protocol directly, using only the Python standard library. It walks the network breadth-first from DNS seeds: one short handshake per node, then a `getaddr`. For each node it records:

- protocol version, user agent (client and version), advertised service bits, best block height, relay flag
- TCP connect latency and handshake latency
- the addresses the node returned, from both legacy `addr` and BIP 155 `addrv2` (IPv4, IPv6, Tor v3, I2P, CJDNS)

`btcrawl analyze` turns a crawl into a report covering client diversity, protocol versions, service flags, chain-tip agreement, latency CDF, gossiped address types and the address-gossip graph.

It is the measurement half of my research on **P2P-layer privacy in cryptocurrency networks**. The simulation half is [p2p-deanon-sim](https://github.com/aashitashyam/p2p-deanon-sim).

## Quick start

```bash
pip install -r requirements.txt        # numpy, matplotlib, networkx (analysis only)
python -m pytest -q                    # 19 tests incl. end-to-end crawl of fake nodes
python examples/local_demo.py          # offline: crawl a 40-node fake network on localhost

python -m btcrawl probe 203.0.113.5:8333                       # one node
python -m btcrawl crawl --max-nodes 2000 --out data/crawl.jsonl # live crawl (mainnet)
python -m btcrawl analyze data/crawl.jsonl --figures figures/
```

`--network testnet3|signet|regtest` switches magic bytes, default ports and DNS seeds.

## How it works

```
DNS seeds ──► queue ──► worker pool (asyncio, bounded concurrency)
                 ▲          │  connect → version → sendaddrv2+verack → getaddr
                 │          ▼
                 └── new public IPs from addr / addrv2      ──► crawl.jsonl (one record per node)
```

- **`protocol.py`**: message framing (magic, command, length, double-SHA256 checksum), CompactSize, `version`, `addr`, `addrv2` (BIP 155). Strict bounds checks: truncated payloads, bad checksums, wrong magic and over-long address lists raise `ProtocolError`.
- **`crawler.py`**: the async probe state machine and the breadth-first crawl. The probe sends `sendaddrv2` before `verack`, as BIP 155 requires, and answers `ping`. It stops at the first large `addr` reply, which is the `getaddr` response; small messages are gossip.
- **`fakenode.py`**: a minimal fake peer used by the tests and the offline demo, so the full crawl path is tested without touching the real network.
- **`analyze.py`**: report and figures.

Each line of `crawl.jsonl` looks like this:

```json
{"host": "203.0.113.5", "port": 8333, "ok": true, "connect_ms": 41.3, "handshake_ms": 88.0,
 "version": 70016, "user_agent": "/Satoshi:27.1.0/", "services_names": ["NETWORK", "WITNESS", "NETWORK_LIMITED"],
 "start_height": 870123, "relay": true, "addr_count": 1000, "addr_networks": {"ipv4": 612, "ipv6": 141, "torv3": 247}, "addrs": [...]}
```

## Responsible measurement

This tool measures the network. It does not track users.

- It **never requests or announces transactions, blocks or inventory**. It sends `relay = false` and advertises no services.
- It makes **one short-lived connection per node** with bounded global concurrency (default 64). There is an optional hard cap (`--max-nodes`).
- It **never contacts** private, reserved, Tor, I2P or CJDNS addresses. Those are counted, not dialled.
- The user agent `/btcrawl:0.1.0/` identifies the crawler honestly.
- Published datasets should aggregate or truncate IP addresses.

## What address data can and cannot tell you

A node's `getaddr` reply is a sample of its **address manager**, not its list of current connections. So the address-gossip graph is *not* the network topology. Inferring actual connections takes active techniques such as timing analysis, address-timestamp leakage or transaction-based probing (e.g. TxProbe), and those raise real ethical questions on mainnet. This crawler deliberately stays passive. Topology-inference experiments belong on testnet, signet or private regtest networks.

## Roadmap

- [ ] Periodic snapshots for churn and node-lifetime analysis
- [ ] AS / geolocation aggregation from public routing data
- [ ] Export measured graph and latency distributions into [p2p-deanon-sim](https://github.com/aashitashyam/p2p-deanon-sim)
- [ ] BIP 324 (v2 encrypted transport) handshake support and adoption measurement

## References

- Bitcoin P2P protocol reference: <https://developer.bitcoin.org/reference/p2p_networking.html>
- BIP 155 (addrv2), BIP 324 (v2 transport)
- A. Biryukov, D. Khovratovich, I. Pustogarov. *Deanonymisation of Clients in Bitcoin P2P Network.* ACM CCS 2014.
- S. Delgado-Segura, S. Bakshi, C. Pérez-Solà, J. Litton, A. Pachulski, A. Miller, B. Bhattacharjee. *TxProbe: Discovering Bitcoin's Network Topology Using Orphan Transactions.* FC 2019.
- A. Miller, J. Litton, A. Pachulski, N. Gupta, D. Levin, N. Spring, B. Bhattacharjee. *Discovering Bitcoin's Public Topology and Influential Nodes.* 2015.

## Author

**Aashita Shyam**: M.Tech (Research), Communication Engineering, IIT Bombay · [aashitashyam.github.io](https://aashitashyam.github.io)

MIT licensed.
