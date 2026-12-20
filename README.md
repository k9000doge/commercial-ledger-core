# Commercial Ledger Core

A compact starter prompt for building a **verifiable public record of commercial entities** — companies, relationships, assets, and money flows around a seed cluster — using **primary sources only**.

Give the prompt to any capable AI agent (one that can fetch public pages, run shell commands, and write files). The agent builds a local ledger in which every claim names its primary source, the document date, and the date it was checked, so a stranger can re-check it in a few minutes.

## What's in this repo

| File | Purpose |
|---|---|
| [commercial-ledger-core.md](commercial-ledger-core.md) | The starter prompt. |
| [README.md](README.md) | This file. |
| [LICENSE](LICENSE) | CC0 1.0 Universal (public domain dedication). |

## How to use it

1. **Replace the seed list.** Open [commercial-ledger-core.md](commercial-ledger-core.md) and replace the list in *Section 3. Seed cluster* with your own entities. The current list is a Dogecoin commercial example. Leave the rest of the prompt as it is.
2. **Run it with any capable agent.** Paste the whole prompt into the agent, or point the agent at the file. Tell it the ring limit if you want something other than the default (ring 2).
3. **Collect the Tier 1 outputs.** The agent writes them to an output directory (default ledger/):
   - ledger.json — entities, claims, sources, unknowns, expansion log, run metadata
   - ledger.json.sha256 — SHA-256 of the final ledger.json
   - ledger.schema.json — JSON Schema for the ledger
   - a zero-dependency validator script
   - LEDGER.md — the same data as readable Markdown, newest first
   - CHANGELOG.md — one entry per run
   - VERIFY.md — the re-verification prompt
   - README.md — how to run the validator, plus the contribution rule
4. **Re-verify.** Run VERIFY.md later, or give it to another agent, to fetch each cited source again and report what is confirmed, changed, unreachable, or not found.

## Example seed list (placeholder)

Replace Section 3 with something like:

~~~text
## 3. Seed cluster (replace this)

- Example Holdings plc (country, registry number if known)
- Example Subsidiary Ltd (country)
- Example Foundation (country)
- Trademarks, code organisations, official accounts, domains, and treasury
  addresses that the entity itself publishes.
~~~

Use names only as starting points. The agent finds identifiers, jurisdictions, and status from primary sources and does not assume them.

## Optional later extensions

The core produces the Tier 1 record only. These are optional proposals for later, and none of them is required:

- **Visual layers:** a static HTML dossier, or an interactive presentation.
- **Deeper expansion:** rings beyond the default limit.
- **On-chain distribution:** publishing or inscribing the record.

Whatever is added, the core record must stay checkable from the primary sources it cites.

## Join in

Pick a seed cluster you know, run the starter, and tell us where it works or where it falls short. You can help by re-checking a source, flagging an ambiguous instruction, or proposing a clearer way to record an unknown. You don't need to build a whole ledger to contribute.

[Open a GitHub issue](https://github.com/k9000doge/commercial-ledger-core/issues/new) with one concrete example. For a correction, include the claim, the primary-source URL, a short exact quote, and the document date. If a source is missing or unreachable, say what you checked and when. Please leave out private material and personal contact details.

## License

[CC0 1.0 Universal](LICENSE). You may copy, modify, and use this starter for any purpose without asking permission.
