# models-metadata example: the route's own facts, read from the listing

A runnable reference client for the [models-metadata](https://github.com/0xCopy/models-metadata)
contract, plus the server fixture it verifies against. A listing item may carry `describedby`
(OCI descriptors); the first `application/json` descriptor's inline `data` is the facts document
for that model (context window, output cap, modalities, limits).

## Integration point in Claude Code

Where Claude Code resolves a model's usable context (the documented 1M-context behaviour and
compaction thresholds): facts `limit.context` would take precedence over bundled defaults and
sit under explicit user configuration (contract precedence C4 in
[integrations/CONTRACT.md](https://github.com/0xCopy/models-metadata/blob/per-provider-capture/integrations/CONTRACT.md)).

## Run it

    bun check.ts server-listing.json claude-sonnet-5.5
    # {"model":"claude-sonnet-5.5","layer":"provider"}

`check.ts` decodes the descriptor, verifies size and sha256 over the exact bytes, and reads
limits type-checked. Any failure (no descriptor, bad digest, bad base64) is a warning and
exit 0 — the client then behaves exactly as it does today.

Files: `check.ts` (client), `server-listing.json` + `server-facts.json` (host side, contract
H1-H4), `grammar.v0.paths.tsv` (the v0 grammar a fuller checker validates keys against).
Spec: https://github.com/0xCopy/models-metadata

## Generated from Arazzo

`effective.json` is generated, not hand-written: `scripts/resolve.py` in the spec repo resolves
the `anthropic` workflow of `arazzo/claude-sonnet-5.5/arazzo.json` statically (facts documents
only, no network) into the merged layers a client adapter reads first (`jq '.effective.limit' effective.json`).
