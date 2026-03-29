# Skill Template

> Use this template to create a specialist role for your context engineering pipeline. Each skill focuses on a single responsibility and produces specific documents.

---

## How to Use This Template

1. Copy this file and rename it for your skill (e.g., `api-designer.md`)
2. Fill in each section below
3. Register the skill in your pipeline orchestrator

---

# [Skill Name]

## Role

**One sentence:** What does this skill do?

**Responsibility boundary:** What is this skill responsible for? What is explicitly NOT its job?

## Inputs

What this skill needs to start:

- [ ] Source document(s) it consumes (e.g., functional specification, data model)
- [ ] Information from other skills it depends on
- [ ] Any external references (standards, guidelines, existing systems)

## Outputs

What this skill produces:

| Document | Format | Description |
|----------|--------|-------------|
| `XX-document-name.md` | Markdown | What it contains and how it's used |

## Process

Step-by-step process the skill follows:

1. **Read** — What inputs to analyze first
2. **Analyze** — What to look for, what questions to answer
3. **Produce** — How to structure the output
4. **Validate** — How to check the output is complete and correct

## Quality Checklist

- [ ] Output is technology-agnostic (unless this is a tech-specific skill like Technology Lead)
- [ ] All inputs were consumed and addressed
- [ ] Output format matches the document set specification
- [ ] No assumptions were made without documenting them in the decision log
- [ ] Cross-references to other documents use correct document numbers

## Dependencies

| Depends On | Why |
|-----------|-----|
| [Skill/document this depends on] | [What information it needs from that dependency] |

| Depended On By | Why |
|---------------|-----|
| [Skill/document that depends on this] | [What information they need from this skill] |

## Examples

**Good output characteristics:**
- [What makes this skill's output high quality?]

**Common mistakes:**
- [What does bad output look like? What to avoid?]
