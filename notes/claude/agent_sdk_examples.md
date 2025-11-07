```yaml
llm_readable: true
schema_version: 1
generated_at: 2025-11-07
purpose: "Pseudo-examples to illustrate agent + skill invocation flows without depending on specific SDK syntax."
notes: "This file uses language-agnostic pseudocode and message-shapes to avoid inaccuracies. Map these to your SDK of choice."

concepts:
  agent: "Reasoning loop that decides when to call a skill and how to use its result."
  skill: "Callable capability with name, description, and JSON schema parameters."
  session: "Conversation/task state spanning multiple steps."
  event_stream: "Structured messages for thoughts, tool calls, and results."

interfaces:
  skill_definition:
    name: string
    description: string
    parameters_schema: json_schema
    confirmation_required: boolean
    permissions_scopes: [string]

  tool_call_message:
    type: "tool_call"
    name: string  # skill name
    arguments: object  # must validate against parameters_schema

  tool_result_message:
    type: "tool_result"
    name: string  # skill name
    result: object | string
    error: optional string

flows:
  quick_start:
    - "Initialize agent runtime"
    - "Register pre-built skills you plan to allow"
    - "Start session with system+user messages"
    - "Consume events; on tool_call, dispatch to implementation"
    - "Post tool_result back into stream"
    - "Render final assistant message"

examples:
  register_skills:
    description: "Define Memory and Web Fetch skills with minimal JSON schema."
    definitions:
      - name: memory.write
        description: "Store a short user fact for later recall."
        parameters_schema:
          type: object
          required: [key, value]
          properties:
            key: { type: string, maxLength: 80 }
            value: { type: string, maxLength: 500 }
        confirmation_required: false
        permissions_scopes: ["memory:write"]
      - name: web.fetch
        description: "Fetch a URL and return text content."
        parameters_schema:
          type: object
          required: [url]
          properties:
            url: { type: string, format: uri }
            timeout_ms: { type: integer, minimum: 1000, maximum: 60000 }
        confirmation_required: false
        permissions_scopes: ["net:read"]

  tool_call_dispatch:
    description: "Pseudo-code for dispatching tool calls."
    pseudo:
      - match tool_call.name
      - case "memory.write": call memory_store(arguments.key, arguments.value)
      - case "web.fetch": call fetch_url(arguments.url, arguments.timeout_ms)
      - on error: return tool_result with error field populated

  end_to_end_chat:
    input_messages:
      - role: system
        content: "Be helpful. Use tools when beneficial."
      - role: user
        content: "Please summarize the article at https://example.com/blog"
    agent_events:
      - type: thought
        content: "Need to fetch URL; using web.fetch."
      - type: tool_call
        name: "web.fetch"
        arguments: { url: "https://example.com/blog", timeout_ms: 5000 }
      - type: tool_result
        name: "web.fetch"
        result: { text: "...article text..." }
      - type: thought
        content: "Summarize fetched text in 5 bullets."
      - type: assistant
        content: "- Bullet 1 ..."

logging_and_safety:
  - "Log tool calls (name, redacted args, duration, outcome)."
  - "Enforce JSON schema validation before dispatch."
  - "Require confirmation for high-risk scopes (fs:write, system:modify)."
  - "Apply timeouts and size limits to tool outputs."
```
