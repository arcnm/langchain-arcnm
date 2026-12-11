# AGENTS.md

`langchain-arcnm` is a Python package that gives a LangChain or LangGraph
agent the ARCNM REST API as tools: price a part from a CAD file, read the
result and its cost sheet, compare lot sizes. Published on PyPI.

## Layout

- `langchain_arcnm/_client.py`: the HTTP client. It sends the API key
  (`ARCNM_API_KEY`, or `api_key`) as `X-API-Key`.
- `langchain_arcnm/tools.py`, `toolkit.py`: the tools and `ArcnmToolkit`.
- `tests/unit_tests/`: offline tests; sockets are disabled.
- `tests/integration_tests/`: calls the live API; skipped without
  `ARCNM_API_KEY`.
- `arcnm-contract.json`: every operation the client calls, with the fields it
  sends and reads. Add an entry when the client calls something new.

## Checks

Python 3.10 or newer (CI tests 3.10 and 3.13), with [uv](https://docs.astral.sh/uv/):

```bash
uv sync --all-groups
make lint    # ruff check, ruff format --check, mypy
make test    # unit tests, offline
uv build
```

CI runs the same on every pull request. `make format` fixes formatting.

`make integration_test` needs `ARCNM_API_KEY` and starts no calculation.
`BILLABLE=1 make integration_test` also quotes the sample part, which uses
one calculation. Don't run that unless the person you work for asks.

## What a call costs

- A calculation is billed only when it succeeds: one part in one costing
  environment is one calculation. Failed runs, `4xx`/`5xx` responses and
  `Idempotency-Key` replays cost nothing. Reading a result costs nothing.
- Reads need the `parts:read` scope; starting or cancelling a calculation
  needs `parts:write`.

Never commit a key.

## Where ARCNM is described

- API description (OpenAPI 3.1): https://api.arcnm.io/api/v1/openapi-public.json
- Documentation: https://arcnm.io/docs · index for agents: https://arcnm.io/llms.txt
- MCP server, with an account: `https://api.arcnm.io/mcp-server/mcp`
- Pay-per-call MCP server, no account: `https://api.arcnm.io/mcp-server/pay/mcp`

Some tool names here differ from the MCP server's; the README lists them.
Check every path and field against the API description before you use it.
