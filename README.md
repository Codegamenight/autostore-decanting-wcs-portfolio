# AutoStore-style Decanting WCS

Independent Python warehouse control system demonstration by Victor Olaye. Models decant orders, simulated robot and port behaviour, state transitions and execution traces without proprietary AutoStore internals.

## Design focus

- API-first WMS/WCS integration patterns
- Deterministic order state transitions
- Simulated robot interactions and operational traceability
- Fault injection, operator recovery guidance and observability concepts

## Repository structure

- [Application source](src/)
- [Tests](tests/)
- [Project configuration](pyproject.toml)

## Local demonstration

Inspect the project configuration and install its declared dependencies in an isolated Python environment. The documented entry point is:

```bash
python -m uvicorn app.main:app --app-dir src --reload
```

Open http://127.0.0.1:8000/docs to inspect the available API. The documented example uses POST `/decant/order` with this payload (check against the current schema):

```json
{"sku":"SKU-123","quantity":5,"bin_id":"BIN-A01"}
```

Run the included tests using pytest after installing test dependencies. Runtime results have not been independently verified in this documentation revision.

This is a simulation portfolio, not a validated production integration.

[Professional website](https://victorolaye.com)
