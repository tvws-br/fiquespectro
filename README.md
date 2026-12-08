# Documentation Index

Each subfolder under `docs/` is dedicated to one self-contained set of documentation. This page is the map — use it to find where a given topic lives before searching.

| Location | Contents | Format |
| :--- | :--- | :--- |
| [`cache/`](cache/paws-availble_req_cache.md) | Proposal for caching the BAL's answers to `AVAIL_SPECTRUM_REQ`, `INIT_REQ` and `REGISTRATION_REQ` — lookup within `maxLocationChange`, expiration, behaviour when the BAL is down, configuration, log events and test scenarios. | Markdown |
| [`ruleset/`](ruleset/README.md) | How the API handles the ruleset, compared with what PAWS requires. | Markdown |
| [`logs/`](logs/README.md) | The API's logs: where they are today, the structured logging proposal (`pino`, JSONL, request correlation), and an analysis of the syslog format (RFC 5424) with events, severities and a recommendation. | Markdown |
| [`antena/`](antena/antenna-parameters.md) | Reference for every `params.antenna` variable in `AVAIL_SPECTRUM_REQ` — type, range, validation order, error codes, configuration bounds, and known gaps between spec and implementation. | Markdown |
| [`integrations/`](integrations/external-integrations.md) | Survey of external services the API consumes — elevation, PostgreSQL, Solana blockchain, propagation module: endpoints, protocols, request/response shapes, known failure modes. | Markdown |
| [`middleware/`](middleware/README.md) | How the API is integrated with the middleware (BAL) for `AVAIL_SPECTRUM_REQ` — request, response, channel conversion, error mapping, config, mock mode, liveness — plus the pending work. | Markdown |
| [`modificacoes/`](modificacoes/blockchain-api-interface-map.md) | Pointer to the external spreadsheet mapping how the blockchain interfaces with the API. | Markdown |
| [`examples/`](examples/) | Sample PAWS request/response JSON payloads and ready-to-run `curl` scripts for each message type (`INIT_REQ`, `AVAIL_SPECTRUM_REQ`, `REGISTRATION_REQ`, etc.). | JSON / shell |
| [`configuration_manual/`](configuration_manual/main.tex) | Deployment & configuration manual — architecture, methodology, message reference, customizations, deploy steps, admin services. | LaTeX (compiled to PDF via `make`) |
| [`user_manual/`](user_manual/main.tex) | End-user manual — introduction, usage flow, message reference, error codes. | LaTeX (compiled to PDF via `make`) |
| [`sphinx/`](sphinx/index.rst) | Generated API reference site — architecture, middleware (BAL), PAWS, database, admin, customizations, configuration, security. | reStructuredText (Sphinx build) |
| [`README.pub`](README.pub) | The previous top-level quick-start guide (curl examples index, pointer to the compiled user manual PDF). Kept for reference; superseded as the docs landing page by this file. | Markdown |

## Adding new documentation

New documentation goes in its own topic folder under `docs/`, written as plain Markdown — no LaTeX or Sphinx build step required, so updates stay quick to write and review (see `cache/` and `logs/` for the pattern). Add a row to the table above when you create one.
