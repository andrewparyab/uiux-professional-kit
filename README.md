# Claude UI/UX Professional Kit

این پکیج برای گرفتن خروجی حرفه‌ای‌تر از Claude در طراحی وب‌سایت، Landing Page، Dashboard و Web App ساخته شده است.

## 11 بخش اصلی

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

## بخش‌های تکمیلی

- UX Rules
- Conversion Rules
- Content Rules
- Edge Cases
- Decision Log
- UI/UX Reviewer Agent
- Prompt Templates
- Design Handoff Checklist

## نحوه استفاده

### برای Claude Design
فایل‌های مرتبط با پروژه را Upload کنید و Prompt موجود در `prompts/start-design.md` را اجرا کنید.

### برای Claude Code
کل Folder را در ریشه پروژه قرار دهید. فایل `CLAUDE.md` را با اطلاعات پروژه تکمیل کنید. Skill در مسیر زیر قرار دارد:

```text
.claude/skills/website-uiux/SKILL.md
```

Reviewer Agent نیز در این مسیر قرار دارد:

```text
.claude/agents/uiux-reviewer.md
```

## قانون ساده

- اطلاعات مخصوص پروژه را در `context/` قرار دهید.
- استانداردهای ثابت طراحی را در `.claude/skills/website-uiux/` قرار دهید.
- مقادیر UI و Component Rules را در `design-system/` نگهداری کنید.
- Feedbackها و تصمیم‌های تأییدشده را در `context/decisions.md` ثبت کنید.
