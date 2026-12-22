# Block Explorer

A single-page, read-only block explorer for any EVM JSON-RPC endpoint (built against Hyperledger Besu / QBFT). Paste an RPC URL and browse blocks, transactions, addresses and network health.

## Privacy

- Static site: no backend, no database, no proxy, no analytics.
- The RPC URL and symbol are held in memory only. Nothing is written to `localStorage`, cookies or the URL.
- All RPC calls go from your browser straight to the node you entered.

## Connect via link

`https://<host>/#rpc=https://your-node.example.com&symbol=ETH&theme=dark`

The fragment is never sent to the server. The page reads it once and removes it from the address bar.

## Themes

Light (frosted glass) and dark (black glass). Use the toggle in the header. It follows your system setting on load and is not saved. Add `theme=light` or `theme=dark` to the link to choose one.

## Limits

- On an HTTPS host the browser blocks plain `http://` RPCs (except localhost).
- The node must allow browser requests (CORS).

## Run locally

Open `index.html`, or serve the folder with any static server.
