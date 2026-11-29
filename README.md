# Row & Reason Agent Skills

Agent Skills for Row & Reason products: research and reusable web data with Periplus, and labeling tabular data and measuring label quality with rowlab.

| Skill | Use |
| --- | --- |
| `periplus` | Research with web data: build datasets, extract records, enrich datasets and monitor pages, with provenance and honest coverage |
| `rowlab` | Label manually or with models, measure quality, choose models and run at scale |

These skills supply methodology. Connect the MCP server separately: Periplus with the [live MCP guide](https://docs.periplus.dev/mcp), rowlab with its [MCP guide](https://docs.rowlab.dev/agents/mcp/). Use other tools where they better fit the task. No credentials are bundled.

List the available skills, then install just the ones you want:

```sh
npx skills add row-and-reason/agent-skills --list
npx skills add row-and-reason/agent-skills --skill periplus
npx skills add row-and-reason/agent-skills --skill rowlab
```

Add `-a codex -g` to install globally for Codex.

The independently installable folders are under `skills/`. Installing a skill supplies instructions; it does not connect or sign in to the MCP server.

Each product uses one skill. If you installed the earlier Periplus skills (`periplus-dataset-research`, `periplus-data-extraction`, `periplus-change-monitoring`, `periplus-multi-source-enrichment`) or the earlier three Rowlab skills, remove those installed copies after installing the new one, so agents do not load competing instructions. Manual labeling requires a server exposing `run_answers` and `run_finish`; check the connected server's tool list before using that workflow, whether hosted or self-hosted.
