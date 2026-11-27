# brain.py

[![tests](https://github.com/Shizu0n/llm-wiki-brain/actions/workflows/test.yml/badge.svg)](https://github.com/Shizu0n/llm-wiki-brain/actions/workflows/test.yml)

Deterministic tooling for a markdown knowledge vault that coding agents maintain: the
LLM Wiki pattern (Andrej Karpathy), where sources go into
`raw/`, agents compile them into linked pages under `wiki/`, and every agent session starts with the context
the owner would otherwise have to repeat. One Python file, standard library only, Python 3.9+, Windows, macOS
and Linux. No LLM inside: it checks what the models write instead of asking a model to review itself.

It works with Claude Code, Codex and Antigravity at once (one vault, many agents), and with any other agent
that can run a shell command.

## What it does

| Command | What it is for |
|---|---|
| `status` / `done RAW PAGE...` | which `raw/` files are new, changed or deleted since ingest (hash manifest), and recording an ingest |
| `lint [--file F] [--all]` | frontmatter, every `[[link]]` resolves (Obsidian rules), quote lines match their raw file word for word, orphans, index coverage, dated numbers, stale sources, absolute user paths, non-UTF-8 files; pre-existing problems sit in a baseline, so only new ones fail |
| `context` | the bounded briefing injected at session start: active threads, recent decisions, vault status, marked as data and not instructions |
| `propose` | the one write any agent may do on its own: a capture into `inbox/`, refused when it is a near-duplicate of an earlier capture or of a vault line (trigram Jaccard) |
| `inbox ...` / `events` | triage of captures (merge, accept, reject, never delete) and a calibration summary of those decisions |
| `hook ...` | session-start, pre-edit (blocks edits to existing `raw/` files) and post-edit (lints the page just edited and tells the agent in the same turn) |
| `install` / `doctor` / `setup-state` | merges the hooks and a `capture` skill into `~/.claude`, `~/.codex` and `~/.gemini/config` with backups, and checks the machine |

The quote check is the core idea: a summary page that cites `> "exact words" - raw/file.md` fails lint unless
those words are in the raw file, so a hallucinated quote cannot slip into the wiki.

## Try it on the demo vault

`demo-vault/` is a small fictional vault (about ten pages on a student's course project and study notes).

```bash
python brain.py --root demo-vault lint --all     # 0 errors; hot.md is old on purpose, so one warning
python brain.py --root demo-vault context        # what an agent sees at session start
python brain.py --root demo-vault inbox          # one pending capture, flagged OLD
echo "Raft elects a leader by majority vote." > demo-vault/raw/2026-01-20-raft.md
python brain.py --root demo-vault status         # NEW raw/2026-01-20-raft.md
python brain.py --root demo-vault propose --agent me --title "Lease length" \
  --text "Orbit's leader lease is 10 s so failover stays under a minute. Decided 2026-01-20 in the team sync."
# exit 4: it resembles the open question in wiki/concepts/consensus.md; re-run with --confirm if it is new
```

These commands change the demo vault; `git checkout demo-vault` resets it.

On Windows use `python` in PowerShell the same way (replace `\` line continuations with one line).

## Use it in your vault

1. Lay the vault out as in [demo-vault](demo-vault): `raw/`, `wiki/{entities,concepts,topics,sources,outputs}/`,
   `inbox/`, `hot.md`, `index.md`, `log.md`, and a schema in `AGENTS.md` with `CLAUDE.md` holding the single
   line `@AGENTS.md`. The demo's [AGENTS.md](demo-vault/AGENTS.md) is a short starting schema.
2. Either copy `brain.py` and `templates/` into `<vault>/tools/` (it then finds the vault by itself), or keep
   this checkout anywhere and pass `--root <vault>` (hooks installed this way carry `--root`).
3. Optional `.brain/config.json` in the vault, every key optional:

   ```json
   {
     "owner": "Ana",
     "owner_page": "wiki/entities/ana.md",
     "collaboration_page": "wiki/topics/working-with-ana.md",
     "content_rule": "study and project knowledge only; no personal data.",
     "setup_guide": "wiki/topics/setup.md",
     "quote_required_from": "2026-01-01",
     "hook_name": "my-vault",
     "mirror_claude_setup": false,
     "antigravity_bridges": {}
   }
   ```

   `quote_required_from` exempts source pages created before that date (useful when adopting brain.py on an
   existing vault). `mirror_claude_setup: true` makes `install` also copy `~/.claude/CLAUDE.md` to Codex's
   `AGENTS.md` and Antigravity's `GEMINI.md`, and Claude's `permissions.ask` shell rules to both; off by default
   because it overwrites those files. `antigravity_bridges` replays a Claude-format plugin's hook scripts inside
   Antigravity: `{"name": {"dir": ".gemini/config/plugins/name", "session-start": "hooks/a.js",
   "pre-invocation": "hooks/b.js", "touch": []}}`.
4. `python brain.py install --dry-run`, then `python brain.py install`, then `python brain.py doctor`.
   Codex skips new hooks until you trust them once with `/hooks`.

## Cross-platform details

Every file is read and written as UTF-8 with LF; hashes ignore CRLF vs LF; file names are NFC-normalized (macOS
stores NFD); link resolution is case-insensitive and a case collision is an error; hook commands pin the
absolute interpreter path and survive `C:\`, `C:/`, `/c/` (Git Bash) and 8.3 short paths. Claude Code gets
quoted hook commands (bash), Codex and Antigravity unquoted ones (PowerShell and `cmd /c` reject them).

## Tests

```bash
python -m unittest -v
```

About 60 tests against throwaway fixture vaults: a planted false quote, CRLF and accented UTF-8, a cp1252 file,
links inside code, YAML block lists, the baseline ratchet, Git Bash and 8.3 paths, duplicate and paraphrased
captures, hook output for each agent, and install merges that keep every other hook. CI runs them on Ubuntu,
Windows and macOS with Python 3.9 and 3.13.

## Credits

Started from the `brain.py` described in Brucky's "The Second Brain Guide" (X, 2026-10-21), an adaptation of
Andrej Karpathy's LLM Wiki idea, and rewritten for encoding, link resolution, code masking, orphan and TODO
false positives, YAML lists and whole-vault hook noise. Companion project:
[agent-bus](https://github.com/Shizu0n/agent-bus), a message bus that lets these agents work as one team.

## License

MIT, see [LICENSE](LICENSE).
