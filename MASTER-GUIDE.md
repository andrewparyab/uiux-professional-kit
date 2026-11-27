# AI Design Master System
## Complete Framework for Professional UI/UX Design with Claude

This document explains what information should be prepared to obtain professional results from Claude.

---

# Part One: 11 Core Sections

## 1. Project Context

Context is information specific to a project, not general design rules.

### What Should It Include?

- Business overview
- Product or service
- Target audience
- User pain points
- Business objective
- Conversion goal
- Required pages
- Brand voice and personality
- Competitors
- Technical constraints
- Approved decisions
- Unresolved questions

### Key Questions

- Who are we designing for?
- What problem does the user have?
- What is the primary goal of the page?
- What should the user do after viewing the page?

---

## 2. Skill

A skill is a reusable set of instructions for performing a task.

Context changes from project to project, whereas a skill can be reused across multiple projects.

Examples:

- How to design a landing page
- UI/UX checklist
- Responsive design principles
- Accessibility rules
- How to review design output
- Avoiding generic, template-like designs

The skill included in this kit is located at:

```text
.claude/skills/website-uiux/SKILL.md
```

---

## 3. Project Brief

A brief is a concise, actionable version of the project context.

### Minimum Required Information

- What is the business?
- Who is the target audience?
- What problem does the audience face?
- What is the primary goal of the website?
- What is the primary CTA?
- Which pages are required?
- What constraints apply?

---

## 4. Content Map

A content map defines the sections of each page and their order.

### Define the Following for Each Section

- Goal
- Main message
- Required content
- CTA
- Priority
- Trust signal
- Mobile behavior

### Homepage Example

1. Header
2. Hero
3. Trust Signals
4. Pain Points
5. Services
6. Benefits
7. Process
8. Case Study
9. Testimonials
10. FAQ
11. Final CTA
12. Footer

---

## 5. Design System

A design system is a collection of design standards.

### Includes

- Design Tokens
- Components
- Layout Rules
- Responsive Rules
- Interaction States
- Accessibility Rules
- Content Rules
- Usage Guidelines

### Design tokens are part of the design system, not the entire system.

---

## 6. Reference Pack

A reference is more than just a screenshot or a link.

For each reference, specify:

- What do you like?
- What do you dislike?
- Which principle should be extracted?
- What should not be copied?

### Example

```text
Use:
- Editorial typography
- Strong whitespace
- Simple navigation

Do not copy:
- Dark theme
- Purple gradient
- Illustration style
```

---

## 7. Responsive Rules

Simply saying "make it responsive" is not enough.

### Define

- Layout behavior on mobile devices
- Navigation behavior
- Section order
- Card stacking behavior
- Touch target sizes
- Typography scaling
- Breakpoints
- Maximum widths
- Prohibited behaviors, such as horizontal scrolling

---

## 8. Component States

Define the states for every interactive element.

### Core States

- Default
- Hover
- Focus
- Active
- Disabled
- Loading
- Error
- Success
- Empty

---

## 9. Accessibility Rules

### Minimum Standards

- Semantic HTML
- Visible focus states
- Keyboard navigation
- Proper labels
- Text contrast
- Touch targets
- Reduced-motion support
- Screen-reader-friendly content
- Do not convey meaning through color alone

---

## 10. Anti-Pattern List

This file defines what Claude should avoid.

### Examples

- Excessive use of cards
- Random gradients
- Unnecessary glassmorphism
- Oversized, empty hero sections
- Multiple CTAs with equal prominence
- Decorative icons without a purpose
- Generic SaaS aesthetics
- Directly copying references

---

## 11. Review Checklist

Review the output before delivery.

### Review Areas

- Business
- UX
- Visual Design
- Responsive
- Accessibility
- Conversion
- Content
- Edge Cases
- Technical Handoff

---

# Part Two: Important Additional Sections

## 12. UX Rules

Every page should quickly answer these questions:

1. Where am I?
2. What is this product or service?
3. Why should I care?
4. What is the next step?

---

## 13. Conversion Rules

For marketing pages:

- Clear value proposition
- One primary CTA
- Trust Signal
- Social Proof
- Address objections
- Risk Reduction
- CTAs at decision points

---

## 14. Content Rules

Copy should be:

- Clear
- Specific
- Human
- Easy to scan
- Outcome-oriented
- Appropriate for the target audience



Avoid buzzwords, vague claims, and placeholder text in the final version.

---

## 15. Edge Cases

The design should cover the following:

- Empty state
- Error state
- Loading state
- No results
- Long title
- Long name
- Missing image
- Slow network
- Validation error
- Success feedback

---

## 16. Decision Log

Record all feedback and approved decisions so they are not forgotten in subsequent revisions.

---

## 17. Reviewer Agent

Use a separate agent to critique the design.

This agent should review the output from the perspectives of a senior UX designer, UI designer, CRO specialist, accessibility reviewer, and frontend reviewer.

---

## 18. Prompt Templates

Use standardized prompts for starting a design, reviewing it, and revising it to maintain consistent workflow quality.

---

# Recommended File Structure

```text
claude-uiux-professional-kit/
├── README.md
├── CLAUDE.md
├── MASTER-GUIDE.md
├── context/
│   ├── project-context.md
│   ├── project-brief.md
│   ├── content-map.md
│   └── decisions.md
├── design-system/
│   ├── tokens.md
│   ├── components.md
│   ├── responsive-rules.md
│   ├── accessibility.md
│   └── content-guidelines.md
├── references/
│   └── references.md
├── rules/
│   ├── ux-rules.md
│   ├── visual-rules.md
│   ├── conversion-rules.md
│   ├── interaction-states.md
│   ├── edge-cases.md
│   └── anti-patterns.md
├── review/
│   ├── final-checklist.md
│   └── design-handoff.md
├── prompts/
│   ├── start-design.md
│   ├── review-design.md
│   └── revise-design.md
└── .claude/
    ├── skills/
    │   └── website-uiux/
    │       ├── SKILL.md
    │       └── checklist.md
    └── agents/
        └── uiux-reviewer.md
```
