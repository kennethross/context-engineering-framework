# 10 Principles of Context Engineering

> Research-backed principles for getting great results from any AI model.

---

## 1. Context Quality > Model Capability

The model you're using matters less than you think. Research from Princeton NLP's SWE-agent project found that changing the harness — the interface and context provided to the agent — improved benchmark performance more than swapping to a more capable underlying model. Block (formerly Square) measured 2-3x better agent performance on well-documented repositories compared to poorly documented ones. In practice, a mid-tier model with excellent context regularly beats a frontier model operating blind. Chase the context, not the model.

---

## 2. The Harness Is the Product

The model is a commodity. What differentiates one AI-powered workflow from another is the scaffolding: how context is assembled, how tools are selected, how state is managed, and how results are routed. Tobi Lutke, CEO of Shopify, put it plainly when he mandated AI proficiency across engineering teams and described context engineering as the core skill — not prompt crafting. Every team building on the same base model is competing on harness quality. That is where durable advantage lives.

---

## 3. Simple Beats Complex

Elaborate autonomous agent frameworks rarely justify their complexity. Anthropic's widely referenced "Building Effective Agents" paper argues explicitly for simple, composable patterns — prompt chaining, routing, targeted tool use — over sophisticated multi-agent orchestrations. Simon Willison, one of the most careful practitioners writing about AI tooling, reaches the same conclusion from independent observation: fully autonomous agents are brittle, and the most reliable outcomes come from straightforward patterns with well-engineered context at each step. Start with the simplest thing that works, and add complexity only when you can measure the benefit.

---

## 4. The Briefing Document Is the Highest-ROI Intervention

A well-written project overview file — describing what the project does, how to build and test it, what conventions matter, and what to avoid — is the single most impactful thing you can do to improve agent performance. Teams at Anthropic reported that investing 30-60 minutes writing a thorough context file made agents feel like a junior developer who had actually read the onboarding docs. Back-and-forth iteration cycles dropped from five to seven turns down to one or two on well-briefed projects. No other single intervention delivers a comparable return for the time invested.

---

## 5. Agent Instructions Belong in Version Control

`CLAUDE.md`, `.cursorrules`, `AGENTS.md`, `.github/copilot-instructions.md` — these are code, not notes. They should live in the repository, be reviewed in pull requests, and evolve alongside the codebase. When instructions drift outside version control they become stale, invisible to the team, and impossible to audit. Treating agent instructions as versioned artifacts means every team member can improve them, every change is traceable, and the whole team benefits from accumulated learnings rather than one person's local setup.

---

## 6. Mechanical Enforcement > Documentation Alone

Rules in a context file tell the agent what to do. Linters, type checkers, pre-commit hooks, and CI pipelines catch it when the agent doesn't comply. Documentation is aspirational; tooling is structural. The most effective harnesses pair explicit written instructions with automated enforcement that fires on every commit — so a rule that says "always use strict TypeScript" is backed by a type checker that rejects non-conforming code regardless of what the agent intended. The tighter the mechanical guardrails, the less critical it is that the agent perfectly follows every instruction.

---

## 7. Context Window Is RAM

Andrej Karpathy framed this precisely: the context window is the model's RAM, and good AI engineers manage it the way good software engineers manage memory. This means paging relevant information in when it's needed and leaving irrelevant information out, using retrieval-augmented generation to pull documents at query time rather than preloading everything, and using summarization to compress long histories without losing what matters. Curated context consistently outperforms exhaustive context — filling the window with everything you have is the equivalent of loading the entire database into memory and hoping the relevant rows surface.

---

## 8. Feedback Loops Determine Effectiveness

The faster an agent can detect that something went wrong and correct course, the better the end result. This plays out at multiple layers: the agent's own inner loop (run the linter, run the tests, fix errors before reporting done), pre-commit hooks that catch issues before they hit the repository, CI pipelines that verify the full build, and human code review as the final gate. The SWE-agent research formalized this insight by showing that giving agents structured feedback from tool outputs — rather than raw shell access — dramatically improved task completion rates. Design the feedback stack before you design anything else.

---

## 9. Everything That Helps Humans Helps Agents (But Agents Need It More Explicitly)

Strong typing, clear module boundaries, consistent naming conventions, up-to-date documentation, fast test suites — every investment in code quality that benefits human developers also benefits AI agents operating in that codebase. The critical difference is that humans can infer norms from team culture, hallway conversations, and a few weeks of observation. Agents cannot. What a human developer absorbs implicitly over time must be stated explicitly in the context for an agent to use it. This is why agent-friendly codebases look a lot like very well-maintained human codebases — just more deliberate about making the implicit explicit.

---

## 10. Iterate Continuously

The harness is not a one-time setup. When an agent makes a recurring mistake, add a rule that prevents it. When a rule no longer reflects how the codebase works, remove it. When a new dependency or framework enters the project, document it. Context files treated as living documents compound in value over time; context files written once and forgotten degrade into noise. Treat context engineering the way you treat test coverage: something you actively maintain, something you improve when you discover gaps, and something the whole team owns.

---

## References

### Research & Papers

- **SWE-agent** (Princeton NLP) — Yang et al. "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering." Demonstrated that the agent-computer interface (harness) improved benchmark performance more than changing the underlying model. [GitHub: princeton-nlp/SWE-agent](https://github.com/princeton-nlp/SWE-agent)

- **"Building Effective Agents"** (Anthropic, 2024) — Influential blog post arguing for simple, composable agent patterns (prompt chaining, routing, tool use) over complex autonomous frameworks. [anthropic.com/research/building-effective-agents](https://www.anthropic.com/research/building-effective-agents)

### Industry Practitioners & Case Studies

- **Block (formerly Square)** — Internal tooling team measured 2-3x better AI agent performance on well-documented repositories compared to poorly documented ones. Standardized "agent-friendly" documentation formats across engineering teams.

- **Shopify / Tobi Lutke** — CEO mandated AI proficiency across all teams, described context engineering as the core skill. AI usage factored into performance reviews. [Lutke's posts on X, 2025](https://x.com/toaborlutke)

- **Anthropic (Internal)** — Teams investing 30-60 minutes in CLAUDE.md files reported agents "feeling like a junior developer who actually read the onboarding docs." Back-and-forth iterations dropped from 5-7 turns to 1-2 on well-briefed projects.

- **Cursor (Anysphere)** — Internal data showed projects with `.cursorrules` files had measurably higher AI code acceptance rates. Demonstrated that retrieval quality matters more than model capability alone.

### Thought Leaders

- **Andrej Karpathy** — Former Tesla AI Director, OpenAI founding member. Framed LLMs as "operating systems" where the context window is RAM. Popularized the term "context engineering" in mid-2025. [YouTube talks and X posts](https://x.com/kaborlarpathy)

- **Simon Willison** — Creator of Datasette, prolific writer on AI tooling. Consistent advocate for human-in-the-loop patterns with well-engineered context over fully autonomous agents. [simonwillison.net](https://simonwillison.net)

- **Swyx / Shawn Wang** (Latent Space Podcast) — One of the earliest advocates for the term "context engineering." Positions the "AI Engineer" role as fundamentally about context engineering. [latent.space](https://www.latent.space)

- **Amanda Askell** (Anthropic) — Prompt engineering lead whose work on systematic context design is foundational to Claude's system prompt architecture.

- **Alex Albert** (Anthropic) — Popularized the idea that prompt engineering is really information architecture for LLMs. Placement, ordering, and formatting of information materially affects performance.

### Tools & Open Source

- **Aider** (Paul Gauthier) — Open-source AI pair programming tool. Pioneered repository mapping and convention files. Extensively documented how different context strategies affect code generation quality. [aider.chat](https://aider.chat)

- **OpenHands** (formerly OpenDevin) — Open-source autonomous agent platform with sandboxed execution and structured agent loops. [GitHub: All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands)

- **Claude Code** (Anthropic) — CLI agent tool with hierarchical `CLAUDE.md` context files, memory systems, and tool integration. Used to build this framework. [claude.ai](https://claude.ai)

### Agent Instruction File Standards

| File | Tool | Scope |
|------|------|-------|
| `CLAUDE.md` | Claude Code | Hierarchical: `~/`, repo root, subdirectories |
| `.cursorrules` / `.cursor/rules/*.mdc` | Cursor | Project root / glob-scoped |
| `AGENTS.md` | GitHub Copilot Coding Agent | Repo root + subdirectories |
| `GEMINI.md` | Gemini CLI / Jules | Similar to CLAUDE.md |
| `.github/copilot-instructions.md` | GitHub Copilot Chat | Repo-scoped |
