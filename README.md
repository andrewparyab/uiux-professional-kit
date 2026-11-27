# Claude UI/UX Professional Kit

This kit is designed to help Claude produce more professional results when designing websites, landing pages, dashboards, and web apps.

## 11 Core Sections

1. Project Context
2. UI/UX Skill
3. Project Brief
4. Content Map
5. Design System
6. Reference Pack
7. Responsive Rules
8. Component States
9. Accessibility Rules
10. Anti-Pattern List
11. Review Checklist

## Additional Sections

- UX Rules
- Conversion Rules
- Content Rules
- Edge Cases
- Decision Log
- UI/UX Reviewer Agent
- Prompt Templates
- Design Handoff Checklist

## How to Use

### For Claude Design
Upload the files relevant to your project and run the prompt in `prompts/start-design.md`.

### For Claude Code
Place the entire folder in the project root. Complete `CLAUDE.md` with your project information. The skill is located at:

```text
.claude/skills/website-uiux/SKILL.md
```

The reviewer agent is located at:

```text
.claude/agents/uiux-reviewer.md
```

## Simple Rules

- Place project-specific information in `context/`.
- Place reusable design standards in `.claude/skills/website-uiux/`.
- Maintain UI values and component rules in `design-system/`.
- Record feedback and approved decisions in `context/decisions.md`.
