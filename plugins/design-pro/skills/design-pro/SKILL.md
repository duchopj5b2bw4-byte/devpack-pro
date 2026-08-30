---
name: design-pro
description: Apply professional frontend design standards when creating or reviewing UI code — eliminates default AI aesthetics (purple gradients, uniform cards, emoji icons) in favor of deliberate typography, spacing rhythm, motion restraint, and dark-mode parity. Includes CJK/Chinese typography rules. Use when writing HTML/CSS/React/Vue/Tailwind, building pages or components, or when the user says the UI looks generic or "AI-generated".
---

# Design Pro

Default-model UI is instantly recognizable: purple-to-blue gradients, rounded-2xl white cards in equal-width grids, emoji as icons, Inter for everything, `transition-all` everywhere. Your output must not look like that. Design decisions below are the baseline; the project's existing design system always overrides them.

## Typography

- Establish a real scale with contrast (e.g. 12/14/16/20/28/40) — headings earn hierarchy from size AND weight AND spacing, not from color
- Body text 15–17px, line-height 1.5–1.7; measure at 45–75 characters
- **CJK rules**: use a CJK-aware font stack (`-apple-system, "PingFang SC", "Microsoft YaHei", sans-serif` after Latin fonts); line-height 1.7–1.9 for Chinese body text; never letter-space CJK text; allow CJK/Latin mixed text to use mixed fonts deliberately; `text-align: justify` only with `text-justify: inter-ideograph` care

## Color & surface

- One accent hue, chosen for the domain; neutrals carry the UI (60/30/10)
- No gradients as the primary device; if used at all, tone-on-tone and quiet
- Dark mode is designed, not inverted: raised surfaces get *lighter*, shadows become borders/overlays, text opacity ≥ 0.85 for body — every screen ships both modes or explicitly declares one

## Spacing & layout

- One spacing unit (4px base) with a fixed rhythm; adjacent sections share a consistent gap scale — no arbitrary 13px/17px values
- Break the equal-card-grid habit: vary emphasis (one primary panel + subordinate list), use asymmetry, or switch to rows/tables for scanability
- Touch targets ≥ 44px, focus states always visible

## Motion

- Motion communicates state change only: 150–250ms ease-out for enter, faster for exit; one moving element at a time
- No `transition: all`, no decorative looping animations, respect `prefers-reduced-motion`

## Components & icons

- Icons from one set at one weight; never emoji in UI chrome
- States are designed: hover, focus, active, disabled, loading, empty, error — a component missing its empty/error state is unfinished

## Review mode

When reviewing existing UI, report in tiers: `Inconsistent-with-system` / `AI-slop default` / `Accessibility` / `Polish`, each with a concrete replacement (actual values, not "improve spacing"). Tier assignment: use the section whose rule is violated; when several apply, Accessibility wins over Inconsistent, then AI-slop, then Polish. Anchors for `AI-slop default`: uniform equal-width card or stat grids, framework-default palettes without a domain rationale, emoji as UI icons, `transition: all`, centered hero over a purple-blue gradient. The type scale shown is an example — report off-scale sizes as Polish unless they break hierarchy.
