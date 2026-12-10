# Rava-Agent

An open-source, local-first personal agent for Android and Termux, designed around controlled autonomy, auditable tools, and pluggable model providers.

## Project principles

- **Local-first:** keep the core runtime on the user's device where practical.
- **Provider-independent:** support local and hosted models through adapters.
- **Permission-aware:** read-only actions are distinct from edits and sensitive actions.
- **Auditable:** tool activity should be inspectable.
- **Modular:** Android, voice, CLI, and integrations share one core.
- **Secure by default:** never commit credentials, tokens, or private device data.

## Initial scope

The first milestone is a small Python core with a tool registry and explicit permission policy. The first practical integration target is the existing Rava Bridge v5, followed by read-only Ravatronix workspace diagnostics.

## Development

Requires Python 3.11 or newer.

```bash
python -m venv .venv
. .venv/bin/activate
python -m pip install -e ".[dev]"
pytest
```

On Termux, activate the virtual environment with the corresponding shell path.

## Safety model

The initial policy distinguishes:
- `read`: inspect or report information.
- `write`: modify local project data; require explicit approval.
- `sensitive`: destructive, externally visible, or hard-to-reverse actions; require explicit approval.

No model response alone grants permission to execute a tool.

## Status

Early development. APIs may change before the first stable release.
