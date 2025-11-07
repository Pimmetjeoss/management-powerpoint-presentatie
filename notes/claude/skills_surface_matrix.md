```yaml
llm_readable: true
schema_version: 1
generated_at: 2025-11-07
purpose: "Reference matrix of where each pre-built skill is expected to be available. Marked as provisional; verify against live docs."

surfaces:
  - claude_web
  - claude_desktop
  - claude_code
  - agent_sdk

availability:
  - skill: "Bash tool"
    claude_web: unknown
    claude_desktop: unknown
    claude_code: likely
    agent_sdk: likely

  - skill: "Code execution tool"
    claude_web: likely
    claude_desktop: likely
    claude_code: likely
    agent_sdk: likely

  - skill: "Computer use tool"
    claude_web: limited
    claude_desktop: likely
    claude_code: limited
    agent_sdk: likely

  - skill: "Memory tool"
    claude_web: likely
    claude_desktop: likely
    claude_code: likely
    agent_sdk: likely

  - skill: "Text editor tool"
    claude_web: limited
    claude_desktop: likely
    claude_code: likely
    agent_sdk: likely

  - skill: "Web fetch tool"
    claude_web: likely
    claude_desktop: likely
    claude_code: limited
    agent_sdk: likely

  - skill: "Web search tool"
    claude_web: likely
    claude_desktop: likely
    claude_code: limited
    agent_sdk: likely

notes:
  - "This matrix is inferred from static snapshots and common patterns; treat as provisional."
  - "Surface parity can change over time and by org policy/entitlement."
```
