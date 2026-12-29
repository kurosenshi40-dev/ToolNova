---
version: alpha
name: ToolNova
description: A calm, practical daily planner for personal tasks, schedules and focused work.
colors:
  primary: "#5B55D6"
  background: "#F7F8FC"
  surface: "#FFFFFF"
  text: "#20233B"
  muted: "#85899F"
  border: "#ECEEF5"
typography:
  sans:
    fontFamily: "DM Sans, system-ui, sans-serif"
  display:
    fontFamily: "Manrope, DM Sans, system-ui, sans-serif"
rounded:
  sm: "0.625rem"
  md: "0.875rem"
  lg: "1.125rem"
  DEFAULT: "1.375rem"
spacing:
  page-gutter: "1.3125rem"
  section-gap: "1.5625rem"
  content-max: "45rem"
components:
  button: { }
  card: { }
  task-row: { }
  bottom-navigation: { }
---
# ToolNova Design System

## Overview
### Creative North Star
ToolNova should feel like a well-kept personal notebook translated into a dependable Android utility: soft paper surfaces, clear task rows, a violet marker for the current action, and enough warmth to make daily planning inviting without distracting from work.
### Product context and register
- Audience and primary job: people organizing personal, study, work and small-business tasks.
- Target market(s) and evidence: English-first, India-compatible date formatting and device usage.
- Locale(s) and language policy: English interface; date and time use device locale.
- Usage scene: frequent one-handed Android phone use, quick capture and short planning sessions.
- Register: product utility.
- Memorable signature: the violet daily-progress card and compact date stamp.
- Restraint: task names, due dates and completion controls remain visually dominant.
- Anti-references: dense enterprise dashboards, marketing landing pages, gamified streak pressure.
- Token ownership/runtime mapping: this file documents CSS custom properties in src/styles.css; runtime tokens are the :root variables and data-theme dark overrides.

## Colors
Violet is the single expressive accent for primary actions and active navigation. Background and paper surfaces separate layers; muted text is reserved for supporting information. Dark mode swaps surface and text roles while retaining the accent.

## Typography
DM Sans is the body and control face. Manrope is used for brand and large headings. Task content stays compact and readable; supporting labels use uppercase tracking sparingly.

## Layout
A phone-first single-column layout uses a centered 720px maximum width, 21px default page gutters, a fixed bottom navigation and a floating quick-add action. Safe-area insets are included for Android gesture navigation.

## Elevation & Depth
Most cards use a thin border rather than heavy shadows. The daily progress card and floating add button may use soft violet-tinted elevation.

## Shapes
Cards use 17–23px radii; controls use 10–13px radii; task completion controls are circular.

## Components
### Foundational visual states
Buttons and fields expose visible focus rings. Selected navigation and filters use the soft violet surface. Completed tasks are checked and their labels are struck through. Empty states explain the next useful action.
### Buttons and actions
Primary violet is reserved for the next action. Destructive delete remains separate and text-labelled.
### Navigation and data display
Today, Calendar, Focus and Profile are the four persistent bottom destinations. Tasks use compact list rows with category and priority cues.
### Forms and overlays
Task creation and editing use a bottom sheet that remains scrollable above the Android keyboard. Fields have persistent labels.
### Iconography
Simple 1.8px line icons with labels in primary navigation.
### Motion
Short state transitions only; reduced-motion preferences disable transitions.
### Content and data visualization
Use plain verbs, concise labels and local date formatting. Do not imply cloud sync when data is local.

## Do's and Don'ts
- Do keep task capture quick and clear.
- Do preserve readable touch targets and safe-area spacing.
- Don't make empty states look like errors.
- Don't imply that local profiles are verified cloud accounts.
