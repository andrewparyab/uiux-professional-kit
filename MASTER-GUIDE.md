# AI Design Master System
## Complete Framework for Professional UI/UX Design with Claude

این فایل توضیح می‌دهد برای گرفتن خروجی حرفه‌ای از Claude چه اطلاعاتی باید آماده شوند.

---

# بخش اول: 11 مورد اصلی

## 1. Project Context

Context یعنی اطلاعات اختصاصی همان پروژه؛ نه قوانین عمومی طراحی.

### شامل چه چیزهایی باشد؟

- معرفی کسب‌وکار
- محصول یا خدمت
- مخاطب هدف
- مشکلات کاربر
- هدف تجاری
- هدف Conversion
- صفحات موردنیاز
- لحن و شخصیت برند
- رقبا
- محدودیت فنی
- تصمیم‌های تأییدشده
- مواردی که هنوز نامشخص‌اند

### سؤال‌های کلیدی

- برای چه کسی طراحی می‌کنیم؟
- کاربر چه مشکلی دارد؟
- مهم‌ترین هدف صفحه چیست؟
- کاربر بعد از دیدن صفحه باید چه کاری انجام دهد؟

---

## 2. Skill

Skill یعنی دستورالعمل قابل استفاده مجدد برای انجام یک کار.

Context برای هر پروژه تغییر می‌کند؛ اما Skill در پروژه‌های مختلف قابل استفاده است.

مثال:

- نحوه طراحی Landing Page
- چک‌لیست UI/UX
- اصول Responsive
- قواعد Accessibility
- روش بررسی خروجی
- جلوگیری از ظاهر Generic و Template-like

Skill این پکیج در مسیر زیر قرار دارد:

```text
.claude/skills/website-uiux/SKILL.md
```

---

## 3. Project Brief

Brief نسخه خلاصه و اجرایی Context است.

### حداقل اطلاعات

- کسب‌وکار چیست؟
- مخاطب کیست؟
- مشکل مخاطب چیست؟
- هدف اصلی سایت چیست؟
- CTA اصلی چیست؟
- چه صفحه‌هایی نیاز است؟
- چه محدودیت‌هایی وجود دارد؟

---

## 4. Content Map

Content Map مشخص می‌کند هر صفحه چه Sectionهایی دارد و ترتیب آن‌ها چیست.

### برای هر Section مشخص کنید

- Goal
- Main message
- Required content
- CTA
- Priority
- Trust signal
- Mobile behavior

### مثال Homepage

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

Design System مجموعه استانداردهای طراحی است.

### شامل

- Design Tokens
- Components
- Layout Rules
- Responsive Rules
- Interaction States
- Accessibility Rules
- Content Rules
- Usage Guidelines

### Design Tokens بخشی از Design System هستند، نه کل آن.

---

## 6. Reference Pack

Reference فقط Screenshot یا لینک نیست.

برای هر Reference مشخص کنید:

- چه چیزی را می‌پسندید؟
- چه چیزی را نمی‌پسندید؟
- کدام اصل باید استخراج شود؟
- چه چیزی نباید کپی شود؟

### مثال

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

فقط گفتن «Responsive باشد» کافی نیست.

### تعریف کنید

- رفتار Layout در Mobile
- رفتار Navigation
- ترتیب Sectionها
- Stack شدن Cardها
- اندازه Touch Target
- Typography scaling
- Breakpointها
- Max-widthها
- موارد ممنوع مانند Horizontal Scroll

---

## 8. Component States

برای هر عنصر Interactive حالت‌ها را مشخص کنید.

### حالت‌های اصلی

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

### حداقل استانداردها

- Semantic HTML
- Visible focus states
- Keyboard navigation
- Proper labels
- Text contrast
- Touch targets
- Reduced-motion support
- Screen-reader-friendly content
- عدم انتقال معنی فقط با رنگ

---

## 10. Anti-Pattern List

این فایل مشخص می‌کند Claude چه کارهایی نباید انجام دهد.

### مثال

- استفاده بیش‌ازحد از Card
- Gradientهای تصادفی
- Glassmorphism بدون دلیل
- Hero بسیار بزرگ و خالی
- CTAهای متعدد و هم‌ارزش
- آیکن‌های تزئینی بی‌هدف
- ظاهر Generic SaaS
- کپی مستقیم از Reference

---

## 11. Review Checklist

قبل از تحویل، خروجی باید بررسی شود.

### حوزه‌ها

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

# بخش دوم: موارد تکمیلی مهم

## 12. UX Rules

هر صفحه باید سریع به این سؤال‌ها جواب دهد:

1. من کجا هستم؟
2. این محصول یا خدمت چیست؟
3. چرا باید برای من مهم باشد؟
4. قدم بعدی چیست؟

---

## 13. Conversion Rules

برای صفحات Marketing:

- Value Proposition واضح
- یک CTA اصلی
- Trust Signal
- Social Proof
- پاسخ به Objectionها
- Risk Reduction
- CTA در نقاط تصمیم‌گیری

---

## 14. Content Rules

Copy باید:

- واضح
- مشخص
- انسانی
- قابل اسکن
- نتیجه‌محور
- متناسب با مخاطب

باشد.

از Buzzword، Claim مبهم و متن Placeholder در نسخه نهایی اجتناب شود.

---

## 15. Edge Cases

طراحی باید این موارد را پوشش دهد:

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

تمام Feedbackها و تصمیم‌های تأییدشده را ثبت کنید تا در Revisionهای بعدی فراموش نشوند.

---

## 17. Reviewer Agent

یک Agent جدا برای نقد طراحی داشته باشید.

این Agent باید مانند Senior UX Designer، UI Designer، CRO Specialist، Accessibility Reviewer و Frontend Reviewer خروجی را بررسی کند.

---

## 18. Prompt Templates

برای شروع طراحی، Review و Revision از Promptهای استاندارد استفاده کنید تا کیفیت Workflow ثابت بماند.

---

# ساختار فایل پیشنهادی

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
