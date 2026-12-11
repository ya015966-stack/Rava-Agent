# Rava-Agent — Phone Control Architecture Design

**Date:** 2026-12-11  
**Status:** Draft for user review  
**Decision:** Independent Android companion app + Termux agent core + authenticated loopback API  
**Autonomy profile:** Balanced / smart and controlled

## 1. Purpose

Rava-Agent is an independent, local-first personal agent that accepts natural-language and voice instructions, plans multi-step tasks, uses narrowly scoped tools, and controls permitted Android functions through a dedicated companion application.

Rava-Agent is a separate product. It must not be embedded into, depend on, or change the existing Ravatronix Android application or firmware. Ravatronix remains an independent project.

The initial target is the user's Android phone with the Python agent core running in Termux and a dedicated Kotlin Android application providing the device-control boundary.

## 2. Goals

- Accept Persian and other configured natural-language text or voice requests.
- Convert requests into inspectable plans and execute multi-step tasks.
- Open applications and navigate supported Android interfaces.
- Search for media and play it through legitimate sources and their supported apps or APIs.
- Adjust media volume within user-approved limits.
- Access contacts only after runtime permission is granted.
- Start calls through a user-visible confirmation path; never silently place calls.
- Ask for approval before sending messages, purchases, payments, deleting data, or other sensitive or externally visible actions.
- Verify each important step and report completion, partial completion, or failure honestly.
- Keep routine processing and the Termux-to-app control channel on the same device.
- Keep an audit trail that the user can inspect and clear.

## 3. Non-goals for the first release

- No remote control from the public internet.
- No unrestricted shell, arbitrary command execution, or arbitrary code execution exposed to the model.
- No bypassing Android permission prompts, lock screens, app security, or accessibility safeguards.
- No silent calls, messages, purchases, or payments.
- No unauthorized downloading or redistribution of copyrighted media.
- No integration dependency on Ravatronix, Rava Laundry, or their servers.
- No assumption that every third-party app can be controlled reliably; unsupported flows must fail safely.

## 4. Architecture overview

The system has four main runtime parts:

1. **Rava-Agent Android (Kotlin):** standalone user interface, voice/text input, approval screens, permission onboarding, status, and device-control service.
2. **Rava-Agent Core (Python in Termux):** intent interpretation, task planning, model/provider adapters, memory, tool selection, policy evaluation, and task orchestration.
3. **Local authenticated API:** a narrow request/response channel between the Android app and the Termux core, reachable only through loopback on the same device.
4. **Android capability adapters:** explicit adapters for intents, Accessibility, contacts, calls, media sessions, audio volume, and other individually approved capabilities.

Conceptual flow:

`User → Android UI → authenticated loopback API → Agent Core → Policy/Planner → typed tool request → Android capability adapter → verified result`

The model proposes plans; it never grants permissions. Every action is checked by deterministic policy code before execution.

## 5. Component responsibilities

### 5.1 Android companion application

- Provide a dedicated chat/voice interface and task-progress view.
- Display the proposed plan when useful and show approval prompts for gated actions.
- Request Android runtime permissions only when a feature is first needed.
- Host the device-side capability adapters.
- Provide an explicit, user-controlled Accessibility Service for supported UI automation.
- Show which capabilities are enabled and provide a way to revoke or disable them.
- Display execution results and the audit history.

The Android app must remain useful if the Termux core is stopped: it should clearly show that the agent is unavailable rather than pretending commands were executed.

### 5.2 Python core in Termux

- Normalize user requests and maintain task state.
- Build a sequence of typed, bounded tool requests.
- Use provider adapters so model providers can be changed without rewriting tools.
- Keep conversation/task memory local by default.
- Enforce permission policy before every action.
- Track action IDs, approvals, timeouts, retries, and results.
- Never interpret model-generated text as executable shell commands.

### 5.3 Local API

- Bind exclusively to loopback; never listen on all network interfaces.
- Require a high-entropy pairing secret or equivalent authenticated session credential.
- Use scoped authorization, request IDs, expiry, nonce/replay protection, and strict input validation.
- Reject unknown methods, unknown capabilities, oversized payloads, and malformed requests.
- Avoid exposing a generic shell or filesystem endpoint.
- Provide health, capability discovery, task submission, approval response, cancellation, and result retrieval endpoints only.
- Store credentials outside source control with restrictive file permissions; Android-side secrets should use Android Keystore-backed storage where practical.
- Treat localhost as a transport boundary, not as authentication: other local apps may also attempt to connect.

### 5.4 Android capability adapters

Each adapter declares:
- A stable capability identifier.
- Required Android permission or user-enabled system setting.
- Whether it is read-only, state-changing, externally visible, or destructive.
- Its input schema and output schema.
- Whether confirmation is always required.
- A timeout and a verifiable success condition.

Adapters must be allowlisted and narrowly scoped. Accessibility is a controlled UI-automation capability, not a way to bypass app or OS security.

## 6. Balanced autonomy policy

The policy engine uses at least three outcomes: **ALLOW**, **REQUIRE_APPROVAL**, and **DENY**. Unknown actions fail closed.

| Action class | Default behavior |
|---|---|
| Explain, summarize, plan, inspect agent status | Allow |
| Open an installed app or perform a reversible navigation step | Allow |
| Search the web or search within an authorized media service | Allow |
| Play media from an authorized source | Allow, subject to app/provider rules |
| Adjust media volume within the user's configured ceiling | Allow |
| Read contacts | Require Android permission; disclose the purpose |
| Prepare a call | Allow preparation |
| Place a call | Require explicit confirmation immediately before dialing |
| Draft a message | Allow |
| Send a message | Require explicit confirmation of recipient and content |
| Install apps, make purchases, pay, subscribe, or transfer funds | Require explicit, step-specific confirmation; some may remain unsupported |
| Delete files, clear data, or perform irreversible changes | Require explicit confirmation with target and consequences |
| Bypass security controls, access another person's data, or execute arbitrary shell/code | Deny |

Approval tokens must be short-lived and bound to the exact action, target, and input digest. A changed recipient, amount, file, or message invalidates the previous approval. Approval for one step does not authorize later steps.

## 7. Example task flows

### 7.1 Find and play requested music

1. Parse the user's description and identify likely search terms.
2. Search only supported, legitimate sources or installed services.
3. Present or select a suitable result according to the user's instruction and provider capabilities.
4. Open the provider's app or use its supported playback interface.
5. Verify that playback started where the platform exposes reliable state.
6. Set volume only within the configured user limit.
7. Report the source and actual result. If no lawful or supported source is available, explain that and stop.

Rava-Agent must not scrape protected streams, defeat DRM, or fetch unauthorized copies.

### 7.2 Call a saved contact

1. Resolve the requested contact using the granted contacts permission.
2. Show the resolved contact and number for confirmation.
3. On explicit approval, launch the supported call flow.
4. Prefer the system dialer confirmation path; any direct-call capability must be separately permissioned and explicitly enabled by the user.
5. Report whether the dialer/call action was handed off; do not claim the person answered.

### 7.3 General multi-step task

1. Convert the request into a plan with typed actions.
2. Classify each action through policy.
3. Execute allowed actions in sequence.
4. Pause for approval at the first gated action.
5. Verify each result before continuing.
6. Stop safely on denial, timeout, or unexpected UI state.
7. Summarize completed, skipped, and failed steps.

## 8. Android implementation approach

- Kotlin companion app as an independent Android project/module.
- Android Intents for standard app launching and supported system actions.
- Accessibility Service only for user-enabled UI interactions where no safer supported API exists.
- Android runtime permissions for contacts and other protected data.
- AudioManager for bounded volume changes.
- MediaSession/media-controller integration where supported; otherwise hand off to the media provider app.
- Foreground service only when an ongoing user-visible task genuinely requires it, following current Android background-execution rules.
- Speech recognition and text-to-speech behind replaceable interfaces; do not hardwire a single provider.
- Local persistence for settings, task state, and audit history. Sensitive tokens must not be stored in plain preferences.

The exact minimum SDK, target SDK, UI toolkit, and speech provider remain implementation decisions to confirm against the existing development environment before scaffolding.

## 9. Reliability and failure handling

- Every action has a bounded timeout and a typed result.
- Retry only operations known to be safe and idempotent.
- Never blindly repeat calls, messages, purchases, or other externally visible actions after an uncertain result.
- Accessibility automation must check the current screen/state before acting and stop if the expected target is absent or ambiguous.
- Handle Termux process termination, Android process recreation, network/API disconnect, permission revocation, and device restart.
- Persist enough task state to explain interruption; resume only when safe and when no approval becomes stale.
- Clearly distinguish “requested,” “handed off,” “started,” and “verified complete.”

## 10. Privacy and security

- Local-first by default; disclose when a request requires a hosted model or external service.
- Send only the minimum context required to a model/provider.
- Do not log message bodies, contact details, credentials, or private content unless strictly necessary; redact sensitive fields.
- Keep secrets out of Git and logs.
- Do not expose the loopback API through port forwarding, tunnels, or public network interfaces by default.
- Provide a visible control to stop the core connection and disable individual capabilities.
- Maintain an inspectable audit log with timestamps, action names, policy outcomes, approvals, and results, while minimizing personal data.
- Treat tool output, web pages, notifications, and model output as untrusted data; none can alter policy or grant permissions.

## 11. Proposed delivery milestones

1. **Design and repository alignment:** approve this document and reconcile the existing Python scaffold with the independent Android companion architecture.
2. **Core safety foundation:** typed tool contracts, registry, permission policy, approval binding, executor, and focused tests.
3. **Local API prototype:** authenticated loopback pairing, health/status, capability discovery, task submission, cancellation, and result retrieval.
4. **Android companion foundation:** standalone Kotlin app, pairing UI, permission onboarding, task display, and connection lifecycle.
5. **First safe capabilities:** open app, web search handoff, bounded media volume, and supported media playback.
6. **Sensitive capability flows:** contacts lookup and call confirmation; message drafting and separately confirmed sending if later approved.
7. **Hardening:** lifecycle, security, accessibility-state verification, audit controls, and device testing.

Each milestone must include tests and a clear acceptance checklist. No feature is considered complete based only on code generation; it must be run and verified on the target phone where applicable.

## 12. Acceptance criteria for the first usable release

- The Android companion and Termux core are independent from Ravatronix.
- The API is reachable only over loopback and rejects unauthenticated requests.
- The model cannot invoke arbitrary shell commands or bypass policy.
- The user can see and revoke enabled Android capabilities.
- A routine app-opening task can be planned, executed, and verified.
- A supported media search/playback flow reports its real outcome and respects provider rules.
- Volume changes respect a user-configured ceiling.
- A call cannot be placed without a fresh, explicit confirmation.
- The system pauses for approval before sending messages or performing destructive/external actions.
- Failures and partial completion are reported accurately.
- Automated tests cover policy decisions, approval binding, API authentication, malformed requests, and failure handling.

## 13. Open decisions for implementation planning

These are intentionally deferred until repository and device constraints are checked:
- Android minimum/target SDK and UI toolkit.
- Exact local API transport and pairing protocol.
- Whether speech recognition/TTS are on-device or provider-backed.
- Which media providers are available and permitted in the user's region.
- Whether the first Android milestone uses Intents only or includes a narrowly scoped Accessibility Service.
- Which task state must survive process restarts.

## 14. Approval record

The user has approved:
- An independent Rava-Agent Android companion application.
- A Python agent core running in Termux.
- Balanced autonomy with explicit approvals for sensitive actions.
- Local-only communication between the two components through an authenticated loopback API.
- Keeping Ravatronix separate.

**Document status remains Draft until the user reviews and approves this written specification.**
