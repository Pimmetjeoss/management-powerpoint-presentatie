```yaml
llm_readable: true
schema_version: 1
generated_at: 2025-11-07
purpose: "Help an LLM decide when and how to use pre-built Claude skills (tools), including safety and fallback behavior."

surfaces:
  - claude_web
  - claude_desktop
  - claude_code
  - agent_sdk

principles:
  - Prefer reasoning without tools when sufficient.
  - Use exactly one tool at a time unless chaining is necessary.
  - Minimize calls: pick the highest-signal tool for the task.
  - Respect permission scopes and ask for confirmation on risky actions.
  - Log intent, inputs, and outcomes succinctly for observability.

decision_flow:
  - classify_task
  - check_permissions_and_policy
  - choose_skill
  - prepare_minimal_inputs
  - request_confirmation_if_risky
  - invoke_skill
  - validate_output
  - summarize_result_and_next_step

use_cases:
  - name: "Run shell commands"
    patterns: ["list files", "install package locally", "run script", "check process"]
    recommended_skill: "Bash tool"
    preconditions:
      - target environment is accessible and permitted
      - destructive actions require explicit confirmation
    inputs_min:
      command: "single, safe command"
      working_dir: "if relevant"
    safety_checks:
      - block wildcard deletions without confirmation
      - prefer read-only commands first (ls, cat)
    fallback:
      - explain limitations, propose manual steps

  - name: "Execute code (sandbox)"
    patterns: ["run python snippet", "evaluate code", "prototype function"]
    recommended_skill: "Code execution tool"
    preconditions:
      - code and deps fit sandbox constraints
    inputs_min:
      language: "e.g., python"
      code: "concise, testable snippet"
    safety_checks:
      - avoid long-running or networked operations if disallowed
    fallback:
      - provide static reasoning output + pseudo-results

  - name: "Edit or review text files"
    patterns: ["open file", "modify config", "apply patch", "diff"]
    recommended_skill: "Text editor tool"
    preconditions:
      - file path is valid and accessible
    inputs_min:
      file_path: "absolute or workspace-relative"
      operation: "read|write|diff"
      content: "when writing"
    safety_checks:
      - avoid broad rewrites; use targeted edits
    fallback:
      - output unified diff the user can apply

  - name: "Fetch a known URL"
    patterns: ["download page", "fetch API endpoint", "get file"]
    recommended_skill: "Web fetch tool"
    preconditions:
      - URL allowed by policy; no credentials leakage
    inputs_min:
      url: "https://…"
      headers: "optional"
    safety_checks:
      - redact secrets; respect robots/policy
    fallback:
      - describe what to fetch and why, ask user to provide content

  - name: "Search the web"
    patterns: ["find docs", "current info", "discover options"]
    recommended_skill: "Web search tool"
    preconditions:
      - search allowed; latency budget available
    inputs_min:
      query: "precise, with disambiguators"
    safety_checks:
      - verify with multiple sources; cite URLs
    fallback:
      - provide best-effort knowledge and request permission to fetch

  - name: "Recall or persist user context"
    patterns: ["remember preference", "store note", "recall setting"]
    recommended_skill: "Memory tool"
    preconditions:
      - user consent for storing personal data
    inputs_min:
      key: "semantic label"
      value: "short, useful fact"
    safety_checks:
      - do not store sensitive data without explicit consent
    fallback:
      - include the fact in current session summary only

  - name: "Interact with desktop UI"
    patterns: ["click button", "open app", "fill form", "screenshot and act"]
    recommended_skill: "Computer use tool"
    preconditions:
      - desktop session available; user granted control
    inputs_min:
      goal: "atomic UI objective"
      constraints: "apps, time, steps"
    safety_checks:
      - request confirmation for irreversible actions
    fallback:
      - provide step-by-step instructions the user can perform

risk_matrix:
  low:
    examples: ["read file", "list directory", "fetch public URL"]
    confirmation: "not required"
  medium:
    examples: ["small code run", "edit file with backup", "desktop form fill"]
    confirmation: "recommended"
  high:
    examples: ["delete/overwrite files", "system changes", "sensitive data handling"]
    confirmation: "required"

outputs_policy:
  - Always summarize what was done, inputs used, and result.
  - Provide next step or ask a clarifying question.
  - Include citations (URLs/paths) when relevant.
```

