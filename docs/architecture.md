# Architecture

## Runtime layers

- **Core:** coordinates requests and tool execution.
- **Providers:** adapts local or hosted language models to a shared interface.
- **Tools:** exposes narrowly scoped capabilities.
- **Permissions:** decides whether an action is allowed, requires approval, or is denied.
- **Integrations:** connects to Termux, Rava Bridge, Git, and Android APIs.
- **Interfaces:** CLI, Android app, and voice client use the same core.

## Initial trust boundaries

1. Model output is untrusted input, never an authorization decision.
2. Tools declare their required capability before execution.
3. Read-only inspection is separated from local writes.
4. Destructive or externally visible actions require explicit user approval.
5. Secrets are supplied at runtime and never committed to the repository.

## First milestone

Establish the Python package, test setup, and CLI entry point. Then implement the tool registry and permission policy with focused tests before connecting device integrations.
