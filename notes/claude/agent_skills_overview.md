# Agent Skills (Claude Docs) — Notes

Source: https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview#pre-built-agent-skills
Title (HTML): Agent Skills - Claude Docs
Fetched: local copy in notes/claude/skills_overview.html

## Summary
- Skills provide structured, permissioned capabilities that agents can invoke to accomplish tasks.
- Docs cover why/when to use skills, how they work, and where they are available.
- Security and governance are first-class: scopes, confirmations, and organizational sharing controls.
- A pre-built catalog is available; custom skills can be authored for bespoke workflows.
- There are known limits/constraints and cross-surface availability notes.

## Headings (from page)
- Why use Skills
- Using Skills
- How Skills work
- Where Skills work
- Skill structure
- Security considerations
- Available Skills
- Limitations and constraints
- Next steps

## Core Concepts
- Definition: A Skill is a declarative capability with input/output schemas and a clear purpose/description.
- Invocation: The agent selects and calls a skill; results feed the next reasoning step.
- Structure: Name, description, input schema, output format, required permissions, and any environment needs.

## Security & Governance
- Principle of least privilege via scoped permissions.
- Optional user confirmation for sensitive actions.
- Organizational sharing scope and audit trails for oversight.

## Available Skills (catalog)
- The pre-built catalog covers common needs and evolves over time.
- Use the docs page to verify the current list and per-skill requirements.

## Limitations & Constraints
- Skills may be subject to environment/network constraints and policy gates.
- Latency/cost trade-offs vs. pure text reasoning.
- Some capabilities require specific credentials or resource bindings.

## Next Steps
- Try skills in Claude.ai or Claude Code to validate workflows.
- Integrate via Agent SDK for programmatic control and orchestration.
- When needed, author custom skills aligned to internal systems.

