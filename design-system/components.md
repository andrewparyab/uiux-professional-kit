# Components

## General Rules

- Use existing components before creating new ones.
- Keep component behavior predictable.
- Use approved tokens.
- Define all interaction states.
- Avoid adding a Card container when a simple layout is enough.

## Primary Button

- Purpose: Primary conversion action.
- Use: Maximum one visually dominant CTA per section.
- Height: Minimum 44px.
- States: Default, hover, focus, active, disabled, loading.
- Label: Use specific action-oriented text.

## Secondary Button

- Purpose: Supporting action.
- Must not compete visually with Primary Button.

## Text Link

- Use meaningful labels.
- Include hover and keyboard-focus states.

## Input

- Include visible label.
- Placeholder is not a replacement for label.
- Include helper text where necessary.
- States: Default, focus, error, success, disabled.

## Card

- Use only when content needs grouping.
- Avoid repeating identical cards across every section.
- Keep hierarchy visible without relying only on shadows.

## Navbar

- Desktop: Clear primary navigation and CTA.
- Mobile: Collapsed menu with accessible trigger.
- Avoid hiding essential actions.

## Modal

- Use only when interrupting the flow is justified.
- Must support keyboard close and visible close button.
- Trap focus appropriately.

## Accordion

- Use for optional detail, FAQ, and progressive disclosure.
- Do not hide essential information behind accordion by default.

## Table

- Use for real comparison or structured data.
- Provide responsive behavior for small screens.

## Alert

- Use clear language.
- Do not rely only on color.

## Badge

- Use for short status labels only.
