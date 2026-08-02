# Repo Deep Dive — hermes-agent
**Date:** 2026-08-02
**Repository:** `reevesc88/hermes-agent`
**Rotation:** Day 28, Hermes Agent

## Snapshot
- Default branch: `main`
- Repository size: ~302,758 KB, 4,687 tracked files
- Last repository update: 2026-07-28
- Recent activity: CodeRabbit/Copilot review workflow work, Claude 5-family model recognition, dependency updates
- Test surface: ~1,400 test-path files by tree scan
- Open issues reported by repository metadata: 2

## What was reviewed
- `CLAUDE.md`, `README.md`
- `tools/registry.py`
- `agent/memory_manager.py`
- `agent/iteration_budget.py`
- `agent/skill_commands.py`
- `agent/skill_bundles.py`
- `hermes_cli/profiles.py`
- `gateway/session.py`
- Recent commit history and repository tree

## Reusable patterns

### 1. Self-registering tool registry
`tools/registry.py` defines a central `ToolRegistry`. Tool modules register schemas, handlers, toolsets, availability checks, and optional overrides at import time. `discover_builtin_tools()` uses AST inspection to find modules with top-level registration calls, reducing the risk of a second parallel inventory.

Important design choices:
- Registry snapshots are lock-protected so MCP refreshes cannot expose partially-mutated metadata.
- Tool availability checks are cached for roughly 30 seconds, with explicit invalidation for `hermes tools enable/disable` changes.
- Cross-toolset shadowing is rejected unless an explicit override is requested.
- MCP toolsets can be deregistered and rebuilt when the server sends a tools-list-changed notification.

**Applicability:** Directly useful for Conductor's future capability/connector catalog and Travis route/tool discovery. Use the explicit override and availability-gate rules to prevent accidental capability collisions.

### 2. Profile isolation as a complete runtime boundary
`hermes_cli/profiles.py` treats each profile as an independent `HERMES_HOME` with its own config, environment, memory, sessions, skills, gateway, cron, and logs. It also gives subprocesses a profile-specific home so git/ssh/npm/tool credentials do not bleed between profiles.

Clone/export operations have explicit exclusions for infrastructure, caches, databases, bytecode, and nested profiles. A marker file supports opting out of bundled-skill seeding while retaining manual skill installation.

**Applicability:** Strong fit for Conductor multi-agent separation. Each agent identity could receive an isolated workspace/config/memory boundary while sharing only explicitly approved outputs. This supports the existing Travis, Scout, and AI1AU separation model.

### 3. Provider-based memory orchestration
`agent/memory_manager.py` keeps the built-in provider first and permits at most one external provider. It routes provider tools by name, rejects collisions, merges system-prompt and prefetch context, queues background prefetch, and synchronizes completed turns.

Failures are intentionally non-fatal per provider. The manager also adapts to providers with older `sync_turn` signatures by inspecting whether they accept a `messages` keyword. Memory is wrapped in a labelled `<memory-context>` block and sanitised to distinguish recalled context from new user input.

**Applicability:** Directly portable to Conductor memory connectors. Keep the one-external-provider rule, collision handling, graceful degradation, and provenance-labelled context. This is safer than letting multiple memory backends compete silently.

### 4. Iteration budgets with refund semantics
`agent/iteration_budget.py` gives parent and delegated agents independent caps. The default parent cap is 90 and delegated cap is 50. Programmatic `execute_code` turns can refund budget rather than consuming a full iteration. The counter is thread-safe.

**Applicability:** Directly maps to Conductor's delegation discipline and credit control. Track per-task budget separately from the parent conversation budget, and refund non-LLM execution turns where appropriate.

### 5. Platform-aware skill and bundle cache invalidation
`agent/skill_commands.py` invalidates its command cache when the active platform changes, which matters when one gateway serves Telegram and Discord concurrently. `/reload-skills` rescans command metadata but deliberately preserves the system-prompt cache to protect prefix caching. `agent/skill_bundles.py` uses mtime snapshots and profile-aware directories.

**Applicability:** Useful for Conductor's skill catalog. Cache keys should include agent/profile/channel scope, while reload should avoid unnecessary prompt-cache invalidation.

### 6. Shared session context for multi-channel gateways
`gateway/session.py` models source platform, sender/chat identity, session key, session ID, and whether a session is shared across users. It supports dynamic system-prompt injection based on source context.

**Applicability:** Useful for future Conductor channel routing and safe identity boundaries. Never merge sessions by display name alone. Use normalised, hashed channel/user/chat identifiers.

## Architectural decisions worth preserving
- `CLAUDE.md` is concise and operational: stack, directory map, commands, known CI limitation, and non-negotiable rules.
- The project forbids direct pushes to `main`; changes flow through branches and PRs.
- Skills are checked before building new capabilities.
- Tool registration, availability, and schema ownership are centralised rather than duplicated by each caller.
- Graceful degradation is explicit: one failed memory/provider integration does not block the rest of the turn.

## Blockers and risks
- The repository is large and multi-surface: Python engine, CLI, gateway, TUI, web, desktop, Docker, and Nix. Do not port the whole architecture into Conductor.
- `CLAUDE.md` documents a pre-existing `nix-lockfile-fix.yml` failure caused by unresolved npm workspace package URLs. Preserve this as a known limitation until the derivation is fixed.
- Hermes has substantial infrastructure complexity that is not appropriate for the cloud-native Conductor baseline. Port the boundaries and governance patterns, not the platform sprawl.
- The repository was last updated 2026-07-28, so the current review is a snapshot rather than proof of live runtime health.

## Recommended next actions
1. Add a lightweight `CapabilityRegistry` to Conductor based on the Hermes registry, with collision rejection, availability checks, and explicit overrides.
2. Define agent isolation boundaries for Conductor using profile-like directories/records before adding more sub-agent runtime features.
3. Add per-agent iteration/credit budgets and refund rules to the delegation layer.
4. Preserve memory provenance and graceful provider failure in the next Conductor memory design.

## Output protocol
- What was reviewed: repository tree, recent commits, core registry/memory/profile/session/budget files.
- What was completed: findings extracted and saved for the repo-dive record.
- What is blocked: Hermes Nix workspace lockfile issue remains documented upstream; no runtime deployment validation was performed.
- What needs Conductor review: capability registry, profile isolation, delegation budgets, and memory provider boundary.
- Exact file paths reviewed: `CLAUDE.md`, `README.md`, `tools/registry.py`, `agent/memory_manager.py`, `agent/iteration_budget.py`, `agent/skill_commands.py`, `agent/skill_bundles.py`, `hermes_cli/profiles.py`, `gateway/session.py`.
- Next recommended action: port the registry and budget patterns into Conductor as separate, tested layers.
