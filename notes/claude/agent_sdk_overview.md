# Agent SDK Overview (Claude Docs) — Notes

Source: https://docs.claude.com/en/api/agent-sdk/overview
Title (HTML): Agent SDK overview - Claude Docs
Fetched: local copy in notes/claude/agent_sdk_overview.html

## Summary
- The Agent SDK provides programmatic primitives to build, run, and orchestrate Claude-powered agents.
- It outlines installation options, SDK choices, core concepts, and building workflows.
- Guidance covers why to use the SDK, common use cases, and links to changelog/resources.

## Headings (from page)
- Installation
- SDK Options
- Why use the Claude Agent SDK?
- What can you build with the SDK?
- Core Concepts
- Building with the Claude Agent SDK
- Reporting Bugs
- Changelog
- Related Resources

## Core Concepts (typical)
- Agents: stateful reasoning entities that decide when to call tools/skills.
- Skills/Tools: callable capabilities with schemas and permissions.
- Sessions/State: conversation or task context maintained across steps.
- Events/Streaming: structured event stream for tool-use, thoughts, and outputs.

## What You Can Build (examples)
- Interactive assistants (chat, support, coding, data Q&A).
- Automation flows that invoke external systems via skills.
- Retrieval-augmented experiences and multi-step task runners.

## Practical Notes
- Choose an SDK option that fits your stack and deployment.
- Model selection, streaming, and tool integration impact latency/cost.
- Implement logging/telemetry for observability and debugging.

## Next Steps
- Install the SDK and run a quick-start sample.
- Register/enable required skills and validate end-to-end invocations.
- Add monitoring and guardrails before production rollout.

