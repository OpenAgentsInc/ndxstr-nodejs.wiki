Brainstorming a Nostr indexing node.

## Why

Modern applications may want:
- More advanced querying than currently supported by Nostr relays
- Receiving messages in a batch via API, not one at a time over a websocket
- Fewer cryptographic operations done client-side

## Solution

- A server that pulls events from all known relays, storing them forever-ish

## MVP Design

- NodeJS
- TypeScript
- Postgres?
- GraphQL?