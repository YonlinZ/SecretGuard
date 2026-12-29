# SecretGuard — Project Development Instructions

## 1. Project Overview

SecretGuard is a local-first AI Data Loss Prevention (DLP) platform designed to detect, protect, and locally restore sensitive information before it is exposed to external AI services.

The first supported AI tool is Codex CLI. The architecture must remain extensible so that other AI coding agents and AI tools can be integrated through independent Adapters in the future.

### Primary objectives

1. Detect sensitive information in project files, prompts, tool arguments, and tool outputs wherever the integration exposes them.
2. Automatically replace detectable sensitive information with stable placeholders wherever content rewriting is supported.
3. Keep original sensitive values exclusively on the local machine.
4. Restore original values only at explicitly trusted local write boundaries.
5. Provide auditable coverage information, including unsupported interception channels.
6. Avoid requiring a reverse proxy, WSL2, or a duplicated project workspace.

### Confirmed decisions

- Project name: SecretGuard.
- Language: C#.
- Framework: .NET 10 LTS.
- Platform: Windows 11.
- Protection strategy: automatic redaction with local mapping-based restoration.
- Integration strategy: full plugin implementation, starting with Codex CLI Hooks.
- Security objective: protect all outbound content that can actually be intercepted and modified or blocked by the integration.
- Source project files are accessed directly. Do not create a complete project copy or a separate mirrored workspace.
- The `.git` directory must not be exposed to the scanning and restoration pipeline by default.
- The Core layer must not depend on Codex-specific APIs.

## 2. Mandatory Security Principles

### 2.1 Local-first security

- Original secrets must never be sent to external AI models or third-party relay services.
- The Vault must be accessible only through SecretGuard-controlled interfaces.
- Never store plaintext secrets in application logs, audit records, exception messages, diagnostic output, or temporary files.
- Never include original sensitive values in test failure messages.
- Never transmit Vault contents to external services.
- Do not implement telemetry that collects sensitive values.

### 2.2 Honest enforcement boundaries

Codex Hooks are not a universal request interception mechanism.

The implementation must distinguish:

- Detectable: content can be inspected.
- Rewritable: content can be modified before reaching the next stage.
- Blockable: the operation can be stopped.
- Observable: the event can be audited but cannot be modified or blocked.
- Unsupported: the integration does not expose the relevant channel.

Never claim that a channel is protected by automatic redaction unless the actual integration can rewrite the content.

In particular:

- UserPromptSubmit can inspect and block a prompt, but cannot replace the submitted prompt with a sanitized version.
- PreToolUse can block tool calls and rewrite supported tool input through updatedInput.
- PostToolUse can detect and block propagation of a result, but cannot replace the complete original result with a sanitized result.
- PreModelRequest and PostModelRequest are observational hooks. They cannot modify model context or block requests.
- Hosted tools and specialized tool paths may not be covered by local tool hooks.

When automatic rewriting is impossible, use detection and blocking where supported, then report the limitation accurately.

Never silently downgrade a security action into a no-op.

### 2.3 Restoration restrictions

- Model responses must remain sanitized.
- Do not automatically restore secrets in model-visible content.
- Restore only at explicitly trusted local write boundaries.
- Restoration must be exact and must not alter unrelated content.
- Never restore unknown, malformed, or ambiguous placeholders.
- Never restore content into an untrusted destination.

### 2.4 Fail-safe behavior

Define and implement explicit failure policies.

- Vault unavailable: never send original secrets intentionally.
- Detection failure: report the failure and apply the configured security policy.
- Invalid hook payload: do not assume the content is safe.
- Unsupported hook event: record the coverage gap.
- Restoration failure: do not silently write partially restored content.
- Unexpected exception: never expose secret values in diagnostics.

## 3. Architecture

Use a layered, modular architecture.

Required projects:

- SecretGuard.Abstractions
- SecretGuard.Core
- SecretGuard.Detectors
- SecretGuard.Transformers
- SecretGuard.Vault
- SecretGuard.Audit
- SecretGuard.Adapters.Codex
- SecretGuard.Cli

Tests must be separated into unit, adapter, and integration test projects.

### Dependency rules

1. Abstractions contains shared contracts and domain types.
2. Core depends on Abstractions and orchestrates protection workflows.
3. Detectors implement sensitive information detection.
4. Transformers implement redaction and restoration.
5. Vault manages encrypted local mappings.
6. Audit records security events without plaintext secrets.
7. Adapters.Codex translates Codex lifecycle events into generic Core operations.
8. CLI manages installation, configuration, diagnosis, and maintenance.
9. Core must never reference Codex-specific implementation classes.
10. Avoid unnecessary abstractions, frameworks, and dependencies.

## 4. Sensitive Information Detection

The initial detector set must cover:

### Credentials

- API keys and access tokens.
- Bearer tokens.
- Passwords and secrets.
- Private keys.
- Common cloud provider credentials.
- Database usernames and passwords.

### Connection strings

- SQL Server.
- MySQL.
- PostgreSQL.
- SQLite when credentials are present.
- Redis.
- MongoDB.
- Generic URI connection strings containing credentials.

### Configuration files

Pay particular attention to .NET projects:

- appsettings.json
- appsettings.Development.json
- appsettings.Production.json
- appsettings.*.json
- .env and .env.*
- YAML, XML, TOML, INI
- launchSettings.json
- Docker Compose files
- configuration embedded in source code and scripts.

Do not rely exclusively on property names.

Recognize variations such as:

- ApiKey
- API_KEY
- ApiSecret
- ClientSecret
- AccessToken
- ConnectionStrings
- Password
- Secret
- Token

Support configurable detection rules, but do not make broad property-name matching the only detection mechanism.

Avoid excessive false positives. Include confidence scores and detector provenance.

## 5. Placeholder and Vault

Use stable, unique placeholders for repeated occurrences of the same secret within the intended mapping scope.

Examples:

- {{SG_API_KEY_000001}}
- {{SG_DB_CONNECTION_000002}}
- {{SG_PASSWORD_000003}}

Placeholder requirements:

- Unique.
- Predictable format.
- No original secret information embedded.
- Collision-resistant against existing source content.
- Stable across repeated occurrences.
- Scoped to the appropriate project or security context.

Vault requirements:

- Windows DPAPI protection, using the current Windows user as the initial protection boundary.
- Encrypted local mapping storage.
- Atomic writes.
- Concurrency-safe access.
- Integrity validation.
- Explicit project/context scoping.
- No plaintext persistence.
- Safe handling of backups and corruption.
- Never log decrypted mappings.

Keep encryption and storage implementations replaceable through interfaces.

## 6. Codex Adapter

Implement Codex integration using the officially supported plugin and Hooks mechanisms.

Support and document relevant lifecycle events:

- UserPromptSubmit
- PreToolUse
- PostToolUse
- PreModelRequest
- PostModelRequest
- PreCompact
- PostCompact
- SubagentStart
- SubagentStop
- SessionStart
- SessionEnd

Do not assume every event can rewrite content.

Build a capability matrix for each event, documenting:

- Payload fields.
- Inspectability.
- Rewriting capability.
- Blocking capability.
- Restoration eligibility.
- Known limitations.

The Adapter must:

1. Parse hook input from stdin.
2. Validate payload schemas.
3. Invoke the generic protection pipeline.
4. Emit only valid event-specific JSON.
5. Return correct exit codes.
6. Avoid writing diagnostic text to stdout when stdout is reserved for hook protocol data.
7. Support execution from arbitrary working directories.
8. Handle malformed payloads and timeouts safely.

Prefer plugin-bundled hooks and supported plugin manifests. Do not overwrite the user's existing Codex configuration.

Provide installation, upgrade, uninstall, and diagnosis commands.

## 7. Project File Handling

SecretGuard must work directly against the original project.

Do not:

- Copy the entire project into another directory.
- Create a complete shadow workspace.
- Modify `.git` contents.
- Scan `.git` history by default.
- Automatically rewrite original project files during initial scanning.

File processing must:

- Respect exclusions.
- Support file-size limits.
- Avoid binary files unless explicitly supported.
- Use safe encoding detection.
- Preserve original encoding and line endings when modifying files.
- Use atomic writes.
- Detect concurrent file modifications.
- Record file-level audit metadata without recording secrets.

Use file-level difference tracking only where required for trusted local restoration.

## 8. Security Modes

Implement two configurable policy profiles:

### Normal

- Automatically redact content where rewriting is supported.
- Block or warn on detectable sensitive content in unsupported rewriting channels according to the configured policy.
- Record incomplete protection coverage.
- Minimize interruption without silently permitting known leaks.

### Strict

- Require successful detection and enforcement on the configured protected channels.
- Block known sensitive content when safe rewriting is unavailable.
- Fail closed on critical integration or Vault failures.
- Report unsupported channels explicitly.

Do not interpret either mode as a guarantee of complete network-level isolation.

## 9. Engineering Standards

- Use modern C# and .NET 10 conventions.
- Enable nullable reference types.
- Use asynchronous APIs for I/O.
- Use dependency injection where it provides real value.
- Use structured logging with sensitive-data redaction.
- Keep methods focused and testable.
- Prefer explicit domain types over unstructured dictionaries.
- Avoid unnecessary dependencies.
- Use XML documentation for public APIs.
- Follow `.editorconfig` and repository conventions.
- Keep configuration documented and validated.

Before changing existing code:

1. Inspect the repository structure.
2. Read existing documentation and conventions.
3. Understand existing implementations.
4. Avoid replacing working functionality unnecessarily.

After changes:

1. Build the affected projects.
2. Run relevant tests.
3. Run formatting and analyzers.
4. Review the complete Git diff.
5. Check for accidental secret exposure.
6. Report remaining limitations.

## 10. Development Workflow

Follow the phased implementation plan in `docs/TASKBOOK.md`.

- Complete one phase at a time.
- Do not skip acceptance criteria.
- Do not implement future phases prematurely.
- Keep documentation synchronized with implementation.
- Record important architecture decisions in `docs/adr/`.
- Maintain a progress checklist in `docs/DEVELOPMENT_PROGRESS.md`.

For each phase, report:

1. Objectives.
2. Implemented components.
3. Changed files.
4. Build results.
5. Test results.
6. Security findings.
7. Known limitations.
8. Remaining tasks.

Do not claim a feature is complete merely because the code compiles.

## 11. Definition of Done

A feature is complete only when:

- Its implementation is present.
- Relevant automated tests pass.
- Security implications are reviewed.
- Its limitations are documented.
- No plaintext secret is exposed through logs or diagnostics.
- Existing functionality is not unintentionally broken.

Security correctness takes priority over convenience and feature completeness.