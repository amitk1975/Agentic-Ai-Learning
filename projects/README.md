# Projects

One folder per project, named `NN-short-name`, each fully self-contained:

```
NN-short-name/
├── requirements.txt   this project's pinned deps
├── .venv/             its own environment (git-ignored)
├── config.json        its own API keys (git-ignored)
├── .gitignore         project-specific ignores
└── *.ipynb / data
```

New project: make the folder, add `requirements.txt`, then
`python3.12 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`.

| # | Project | Topic |
|---|---------|-------|
| 01 | [01-sentinel-finance](01-sentinel-finance/) | MCP server + LangGraph agent + guardrails |
