# Vault schema (demo)

You maintain Ana's knowledge vault, an LLM Wiki: sources go into `raw/` and never change, agents compile them
into linked pages under `wiki/`, and `tools/brain.py` (or `brain.py --root <this folder>`) checks the result.

## Folders

- `raw/`: immutable sources. Add new files; never edit existing ones (a pre-edit hook blocks it).
- `wiki/`: `entities/`, `concepts/`, `topics/`, `sources/` (one `<slug>-summary.md` per raw file), `outputs/`.
- `inbox/`: captures proposed by any agent with `brain.py propose`; merged into the wiki at curate time.
- `hot.md`: short cache of active threads, recent decisions and key numbers. `index.md`: the page catalog.
- `log.md`: append-only activity log.

## Workflows

1. **Ingest**: `brain.py status`, read the new raw file, write its source summary with at least one quote line
   (`> "exact words" - raw/<file>`), update or create pages, add them to `index.md`, `hot.md` and `log.md`, run
   `brain.py lint` until it exits 0, then `brain.py done raw/<file> <pages...>`.
2. **Curate**: `brain.py inbox`, merge or reject duplicates, fold the rest into pages, then `inbox accept/reject`.
3. **Query**: start from the session block, then `hot.md`, then grep `index.md`, then at most 5 pages.
4. **Capture**: when Ana states a durable fact or decision, `brain.py propose --agent <name> --title ... --text ...`.

## Page format

Frontmatter with `created`, `updated` (ISO dates) and `tags`; `sources:` when the page summarizes raw files.
Every number carries a date (`as of YYYY-MM-DD`). Links are `[[folder/page]]`.
