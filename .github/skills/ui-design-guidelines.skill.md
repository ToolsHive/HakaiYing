---
name: UI Design Guidelines
description: Practical patterns and standards for building HakaiYing's operator-focused interface.
applies-to: Frontend agent
---

## Purpose

This skill provides the Frontend agent with concrete patterns, component structures, and implementation guidance for designing HakaiYing's clean, security-focused UI.

---

## Core Design Principles for HakaiYing

- **Operator clarity**: Every interface element serves a clear, immediate purpose
- **Minimal cognitive load**: Information architecture is logical and predictable
- **Real-time feedback**: Status, results, and errors are immediately visible
- **Security-aware**: No hidden actions; confirmations for destructive or high-impact operations
- **Responsive consistency**: Layouts adapt gracefully but maintain structural integrity

---

## Component Patterns

### Status Indicators

- **Active Scan**: Pulsing or animated indicator (using secondary accent #06B6D4)
- **Completed**: Static checkmark with success color #10B981
- **Failed**: Warning triangle with danger color #EF4444
- **Pending**: Neutral icon with text secondary color #9CA3AF

### Action Buttons

- **Primary action** (run scan, confirm): Primary accent #7C3AED
- **Secondary action** (save, next): Text secondary with border
- **Destructive action** (delete, stop): Danger color #EF4444, requires confirmation
- **Disabled state**: Reduced opacity (30%) with disabled cursor

### Data Display

- **Tables**: Use card background with alternating rows for scanability
- **Large numbers**: Use H2 or H3 weight with success or warning color for emphasis
- **Empty states**: Brief message + next action (not just blank space)
- **Truncation**: Use ellipsis for long text; tooltip on hover

### Form Elements

- **Input fields**: Dark background with text primary color
- **Labels**: Always present and unambiguous
- **Help text**: Small size, text secondary color, positioned below input
- **Validation**: Show errors in-line with danger color; disable submit if invalid
- **Required fields**: Use asterisk (*) consistently

---

## Layout Patterns

### Main Dashboard

```
┌─────────────────────────────────────┐
│ Header (logo, nav, user menu)       │
├─────────────────────────────────────┤
│ ┌────────┐ ┌──────────────────────┐ │
│ │ Sidebar│ │ Main Content Area    │ │
│ │(nav)   │ │ (scans, results)     │ │
│ │        │ │                      │ │
│ └────────┘ └──────────────────────┘ │
└─────────────────────────────────────┘
```

- Sidebar width: 240px (collapsible on mobile)
- Main content: 12-column grid
- Padding: 16px base unit

### Card Layout

- Card background: rgba(17, 24, 39, 0.6)
- Padding: 16px
- Border radius: 8px
- Subtle dividers between sections (using #111827)
- Hover state: slight elevation or border highlight (optional)

### Navigation

- Primary nav: left sidebar or top bar
- Secondary nav: within main content area
- Breadcrumb trail for multi-level flows
- Consistent link colors (secondary accent #06B6D4)

---

## Typography Rules

- **Page titles (H1)**: Top-left, 28px bold, single line where possible
- **Section headers (H2)**: 22px semibold, 8px margin-bottom
- **Subsections (H3)**: 18px medium, 6px margin-bottom
- **Body text**: 14px regular, line-height 1.5
- **Labels & hints**: 12px regular, text secondary color
- **Monospace (code/IDs)**: JetBrains Mono 12px, background color rgba(255,255,255,0.1)

---

## Spacing Standards

- **Page margins**: 24px on desktop, 16px on mobile
- **Section gap**: 24px
- **Component padding**: 16px
- **Element padding**: 8px
- **Text line-height**: 1.5em
- **Icon size**: 20px (standard), 24px (large), 16px (small)

---

## Accessibility & Readability

- **Contrast**: All text meets WCAG AA minimum (4.5:1)
- **Focus states**: Clear visible outline for keyboard navigation
- **Icons + text**: Always combine icons with text labels for clarity
- **Resize text**: Layout should remain usable at 200% zoom
- **Color not alone**: Don't rely on color alone to convey meaning (use text/icons too)
- **Interactive elements**: Minimum 44x44px touch target

---

## Dark Mode (Standard for HakaiYing)

- **Background Primary**: #0B0F17 (very dark navy)
- **Background Secondary**: #111827 (slightly lighter)
- **Text Primary**: #E5E7EB (light gray)
- **Text Secondary**: #9CA3AF (medium gray)
- **Accents**: Use vibrant colors for all interactive elements

---

## Common UI Flows

### Scan Initiation

1. Choose target (input/select)
2. Select scan type / template
3. Review configuration summary
4. Confirm & start button
5. Immediate status feedback

### Results Display

1. Summary card (high-level findings)
2. Expandable details (grouped by severity)
3. Action buttons (export, share, next action)
4. Timestamp & metadata (bottom, small text)

### Error Handling

1. Clear error message (not an error code alone)
2. Context (what action failed)
3. Next action or troubleshooting suggestion
4. Optionally: "Report this issue" link

---

## Implementation Checklist

- [ ] Layout matches grid and spacing rules
- [ ] All text meets contrast requirements
- [ ] Icons + labels present for interactive elements
- [ ] Empty states handled gracefully
- [ ] Form validation visible and helpful
- [ ] Status indicators clear and consistent
- [ ] No hidden or confusing actions
- [ ] Mobile responsive (stack sidebar on mobile)
- [ ] Keyboard navigation works
- [ ] Loading and error states defined

---

## References

- Design System: See Frontend agent color palette and typography
- Project Vision: See Goal agent for clarity + simplicity focus
- Security: See Security agent for safe defaults and confirmations

---
