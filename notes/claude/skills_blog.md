# Introducing Agent Skills — Notes

Source: https://claude.com/blog/skills
Title (HTML): Introducing Agent Skills | Claude
Fetched: local copy in notes/claude/skills_blog.html

## Summary
- Agent Skills are modular, permissioned capabilities Claude can invoke to perform tasks beyond plain text generation.
- Skills are composable and consistent across Claude surfaces (claude.ai, Claude API/Agent SDK, Claude Code).
- Catalog includes pre-built skills and a path to author custom skills for organization-specific workflows.
- Invocations are governed (scopes/permissions), observable, and designed for safe, auditable execution.
- Getting started focuses on enabling skills, assigning permissions, and testing in your chosen surface.

## Key Sections (blog)
- How Skills work
- Skills work with every Claude product
- Getting started
- What’s next

## How Skills Work (conceptual)
- Declaration: A skill exposes a clear name/description, input schema, and expected outputs.
- Invocation loop: The agent decides when to call a skill; inputs are validated; results feed back into the conversation loop.
- Human-in-the-loop: Depending on org policy or sensitivity, the agent may request explicit confirmation before executing a skill.
- Guardrails: Skills run with constrained permissions and are auditable (who/what/when, inputs/outputs).

## Where Skills Work
- Claude.ai (end-user experience)
- Claude API / Agent SDK (programmatic use)
- Claude Code (developer IDE assistant)

## Practical Implications
- Faster prototypes: Plug in pre-built skills instead of wiring bespoke tools.
- Governance: Apply scopes/policies per skill to manage risk and access.
- Observability: Log and track invocations for debugging and compliance.
- Portability: The same skills concept translates across UI, IDE, and API.

## Getting Started (high level)
- Choose surface: Claude.ai, Agent SDK, or Claude Code.
- Enable relevant skills and configure permissions/scopes.
- Provide any required credentials/resources for external systems.
- Test invocations, review logs, and iterate on prompts/skill settings.

## Limits and Considerations
- Skills add latency/cost relative to pure text completion; design for minimal, high-signal calls.
- Some skills may require org approval, API keys, or network access.
- Multi-step workflows may require orchestration or chaining rather than a single call.

## What’s Next (from blog framing)
- Expanding the pre-built skill catalog and improving cross-surface consistency.
- Deeper governance and observability features as enterprise needs evolve.

