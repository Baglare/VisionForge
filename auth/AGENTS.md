# Project instructions: VisionForge: identity-verification

Inherit root AGENTS.md project rules. Routing owner: identity-verification. Relevant tests: tests/test_verification_session.py. These paths are repository-relative; resolve them from the repository root.

## Critical rules

- `verified-session-authority` (`auth/**`, error): Only a fully verified session may retain profile permissions during bounded face-loss grace; a different stable identity or expiry invalidates the prior session.
