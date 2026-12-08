# Claude Code token check

See where your Claude Code tokens actually go. Open the page, pick your `~/.claude/projects` folder, and it reads the session logs **in your browser**. Your logs are never uploaded: `index.html` here makes no network requests (it's one file, check it). The live site adds one optional box at the end where you can type a line of feedback, and only that typed line is sent.

**Live:** https://cc-token-check.musunsai.workers.dev/?from=gh-tc

It shows:

- input, cache-write, cache-read and output tokens per model
- main sessions vs subagents
- how much of your input came after reply 150 of a session
- your heaviest sessions

## What it found on my own logs

![Share of input tokens by reply position](chart.png)

137,076 responses across 1,953 log files:

| | |
|---|---|
| Input that was cache reads (the conversation re-read every turn) | 98.1% |
| Output tokens | 0.32% |
| Input that came after reply #400 of a session | 74.6% |
| Median input per reply, replies 1–10 | 122k |
| Median input per reply, replies 51–150 | 261k |
| Subagent share of all tokens | 29.1% |

Cache reads cost about a tenth of fresh input per token on the API, and Anthropic doesn't publish how they count against subscription limits, so this is volume, not dollars. Full write-up: https://cc-token-check.musunsai.workers.dev/why?from=gh-tc

## Run it locally

Download `index.html` and open it in Chrome or Edge (it uses the folder picker). No build, no dependencies.

## How the numbers are counted

- Every assistant line in `~/.claude/projects/**/*.jsonl` has a `message.usage` block. Streamed responses repeat the same message id, so lines are deduplicated by id.
- Files under a `subagents` path are counted as subagent work.
- "Input" = `input_tokens + cache_creation_input_tokens + cache_read_input_tokens`.

## Related

- [thrift-mode](https://github.com/jota-kit/thrift-mode): free plugin that routes search/listing/file chores to Haiku and Sonnet subagents.
- The handoff hook and session rules I use to keep sessions short are in [Solo Company OS](https://cc-token-check.musunsai.workers.dev/go?from=gh-tc) (paid).

MIT licensed.
