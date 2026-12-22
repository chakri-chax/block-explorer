# Block Explorer

A single-page, read-only block explorer for any EVM JSON-RPC endpoint (built against Hyperledger Besu / QBFT). Paste an RPC URL and browse blocks, transactions, addresses and network health.

## Privacy

- Static site: no backend, no database, no proxy, no analytics.
- The RPC URL and symbol are held in memory only. Nothing is written to `localStorage`, cookies or the URL.
- All RPC calls go from your browser straight to the node you entered.

## Connect via link

`https://<host>/#rpc=https://your-node.example.com&symbol=ETH&theme=aurora`

The fragment is never sent to the server. The page reads it once and removes it from the address bar.

## Themes

Glassmorphism themes: `aurora` (default), `frost` (light), `sunset`, `ocean`, plus a solid `midnight`. Pick one with the swatches in the header. The choice is not saved.

## Limits

- On an HTTPS host the browser blocks plain `http://` RPCs (except localhost).
- The node must allow browser requests (CORS).

## Run locally

Open `index.html`, or serve the folder with any static server.
