# Claude Design — Prompt Repository

**Jira Ticket:** CMTS-2653  
**Parent Epic:** CMTS-2648

A curated collection of reusable prompt templates for wireframe generation and design exploration with Claude.

---

## Table of Contents

1. [Requirement Brief Template](#1-requirement-brief-template)
2. [Single Screen Wireframe](#2-single-screen-wireframe)
3. [Multi-Screen Flow](#3-multi-screen-flow)
4. [Variant Exploration](#4-variant-exploration)
5. [Component Wireframe](#5-component-wireframe)
6. [Responsive Layout](#6-responsive-layout)
7. [Redesign Comparison](#7-redesign-comparison)
8. [Annotation & Handoff](#8-annotation--handoff)
9. [Design System Alignment](#9-design-system-alignment)

---

## 1. Requirement Brief Template

Use this template to structure requirements before generating wireframes.

```
## Wireframe Brief

**Screen Name:** [Name of the screen or feature]
**Platform:** [Web / Mobile iOS / Mobile Android / Tablet / Responsive]
**User Story:** As a [user role], I want to [action] so that [benefit].

### Key User Actions
- [Action 1]
- [Action 2]
- [Action 3]

### Content Inventory
- [Content element 1 — e.g., "User profile card with avatar, name, role"]
- [Content element 2 — e.g., "Data table with 5 columns: Name, Status, Date, Owner, Actions"]
- [Content element 3]

### Constraints
- Design system: [e.g., "Material Design 3" / "Custom — see brand guidelines"]
- Accessibility: [e.g., "WCAG 2.1 AA compliance required"]
- Technical: [e.g., "Must work with React component library"]

### References
- [Link to competitor or inspiration screen]
- [Link to existing screen being redesigned]
```

---

## 2. Single Screen Wireframe

### Template

```
Generate a low-fidelity wireframe for a [SCREEN TYPE] screen.

**Context:** This is part of a [APPLICATION TYPE] used by [TARGET USERS] to [PRIMARY PURPOSE].

**Layout Requirements:**
- [Layout structure — e.g., "Full-width layout with a fixed top navigation bar"]
- [Primary content area — e.g., "Main content area with a two-column grid"]
- [Secondary elements — e.g., "Right sidebar with contextual actions"]

**Components to include:**
1. [Component 1 with details — e.g., "Navigation bar with logo, search, and user menu"]
2. [Component 2 with details — e.g., "Filter panel with dropdowns for status, date range, and category"]
3. [Component 3 with details — e.g., "Data table with sortable columns and row-level actions"]
4. [Component 4 with details — e.g., "Pagination control at the bottom"]

**Information Hierarchy:**
- Most prominent: [e.g., "Page title and primary metric"]
- Secondary: [e.g., "Filter controls and data table"]
- Tertiary: [e.g., "Pagination and bulk actions"]

Describe the wireframe layout in detail, including spacing relationships, component sizing, and visual hierarchy.
```

### Example — Settings Page

```
Generate a low-fidelity wireframe for a Settings page.

**Context:** This is part of a cloud management SaaS platform used by IT administrators
to configure their organization's infrastructure.

**Layout Requirements:**
- Left sidebar navigation with settings categories (General, Security, Integrations, Billing, Team).
- Main content area displaying the selected settings category.
- Fixed top bar with breadcrumb and save/cancel actions.

**Components to include:**
1. Settings category sidebar — vertical list with icons and labels, active state indicator.
2. Settings form — grouped form fields with section headers, text inputs, toggles, and dropdowns.
3. Action bar — sticky bottom bar with "Save Changes" (primary) and "Cancel" (secondary) buttons.
4. Unsaved changes indicator — banner or badge showing unsaved modifications.

**Information Hierarchy:**
- Most prominent: Current category title and description.
- Secondary: Form fields grouped by sub-section.
- Tertiary: Save/Cancel actions.

Describe the wireframe layout in detail.
```

---

## 3. Multi-Screen Flow

### Template

```
Generate wireframes for a [NUMBER]-screen [FLOW TYPE] flow.

**Context:** [Application context and user goal]

**Flow Overview:**
Screen 1 — [Screen name]: [Purpose]
Screen 2 — [Screen name]: [Purpose]
Screen 3 — [Screen name]: [Purpose]
...

**For each screen, include:**
- Screen title and progress indicator (step X of Y).
- Primary content and user input areas.
- Navigation: back button, next/continue CTA, and skip option (where applicable).
- Validation states for form fields (if applicable).

**Navigation Rules:**
- [e.g., "Users can go back to any previous step"]
- [e.g., "Step 3 is optional and can be skipped"]
- [e.g., "Final step shows a summary of all previous inputs"]

**Consistency Requirements:**
- [e.g., "Maintain consistent header, progress bar, and CTA placement across all screens"]
- [e.g., "Use the same form field styles throughout"]

Describe each screen's wireframe in detail, maintaining visual consistency across the flow.
```

### Example — User Registration Flow

```
Generate wireframes for a 4-screen user registration flow.

**Context:** A B2B SaaS application where new users sign up for a team account.

**Flow Overview:**
Screen 1 — Account Creation: Email, password, and terms acceptance.
Screen 2 — Profile Setup: Name, job title, company name, and avatar upload.
Screen 3 — Team Configuration: Team name, invite team members (email list), and role assignment.
Screen 4 — Confirmation: Summary of setup, quick-start guide links, and "Go to Dashboard" CTA.

**For each screen, include:**
- Step indicator (step X of 4) at the top.
- Form fields with labels and placeholder text.
- Primary CTA ("Continue") right-aligned at the bottom.
- Secondary action ("Back") left-aligned at the bottom.
- Field validation indicators.

**Navigation Rules:**
- Users can go back to any previous step; form data is preserved.
- Screen 3 (Team Configuration) can be skipped with a "Set up later" link.
- Screen 4 is read-only and shows a summary.

Describe each screen's wireframe in detail.
```

---

## 4. Variant Exploration

### Template

```
Generate [NUMBER] distinct wireframe variants for a [SCREEN/COMPONENT TYPE].

**Context:** [Application context]

**Base Requirements (shared across all variants):**
- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

**Variation Dimension:** [What should differ between variants — e.g., "layout structure,"
"information hierarchy," "navigation pattern," "content density"]

For each variant:
1. Describe the wireframe layout.
2. Explain the design rationale — why this arrangement works.
3. List pros and cons compared to the other variants.
4. Identify the best use case for this variant.
```

### Example — Dashboard Landing Variants

```
Generate 3 distinct wireframe variants for a dashboard landing page.

**Context:** A project management tool's main dashboard, seen immediately after login.

**Base Requirements:**
- Show active projects (3-8 items typical).
- Display recent activity feed.
- Provide quick-action buttons (New Project, New Task, Invite Member).
- Include a notification indicator.

**Variation Dimension:** Layout structure and information priority.

Variant A: Activity-first — emphasize the activity feed.
Variant B: Projects-first — emphasize the project list.
Variant C: Metrics-first — emphasize summary statistics and charts.

For each variant, describe layout, rationale, pros/cons, and best use case.
```

---

## 5. Component Wireframe

### Template

```
Design a [COMPONENT TYPE] component wireframe.

**Context:** Used within [APPLICATION CONTEXT] for [PURPOSE].

**Component Requirements:**
- States: [e.g., "Default, hover, active, disabled, loading, error, empty"]
- Content: [e.g., "Title, description, status badge, action menu, timestamp"]
- Interactions: [e.g., "Click to expand, hover to show actions, drag to reorder"]
- Responsive behavior: [e.g., "Stacks vertically below 768px"]

**Design System Constraints:**
- [e.g., "Must use 8px grid spacing"]
- [e.g., "Follow existing card component patterns"]

Describe the component in each state, including dimensions, spacing, and interaction hints.
```

---

## 6. Responsive Layout

### Template

```
Generate a responsive wireframe for a [PAGE TYPE] that works across three breakpoints.

**Context:** [Application context]

**Breakpoints:**
- Desktop (≥1200px): [Layout description]
- Tablet (768px–1199px): [Layout description]
- Mobile (<768px): [Layout description]

**Content Priority (mobile-first):**
1. [Highest priority content]
2. [Second priority]
3. [Third priority — may be hidden on mobile]

**Responsive Behaviors:**
- [e.g., "Sidebar collapses to a hamburger menu on mobile"]
- [e.g., "Grid changes from 3 columns to 2 on tablet, 1 on mobile"]
- [e.g., "Data table switches to card list on mobile"]

Describe the layout at each breakpoint, noting what changes and what remains consistent.
```

---

## 7. Redesign Comparison

### Template

```
I'm redesigning a [PAGE/COMPONENT TYPE]. Here is the current design:

**Current State:**
- [Description of current layout]
- [Current pain points — e.g., "Users struggle to find the export button"]
- [Current metrics — e.g., "Task completion rate is 62%"]

**Redesign Goals:**
- [Goal 1 — e.g., "Improve discoverability of key actions"]
- [Goal 2 — e.g., "Reduce cognitive load"]
- [Goal 3 — e.g., "Support new features: batch operations, saved filters"]

**Constraints:**
- [e.g., "Must maintain backward compatibility with existing user workflows"]
- [e.g., "Must integrate with the current navigation structure"]

Generate a wireframe for the redesigned version. For each change, explain the rationale
and how it addresses the stated pain points. Highlight what is preserved from the
current design for continuity.
```

---

## 8. Annotation & Handoff

### Template (follow-up prompt after wireframe generation)

```
Annotate the wireframe with the following details for developer handoff:

1. **Component Names:** Label each UI element with its design system component name
   (e.g., "PrimaryButton," "DataTable," "NavigationSidebar").
2. **Interaction Notes:** Describe click, hover, focus, and keyboard behaviors for
   interactive elements.
3. **Responsive Notes:** Describe how the layout changes at each breakpoint.
4. **Data Binding:** Indicate which fields display dynamic data vs. static content,
   and note the expected data source.
5. **Accessibility:** Note ARIA roles, keyboard navigation order, and screen reader
   announcements for key interactions.
6. **Edge Cases:** Describe empty states, error states, loading states, and
   maximum-content scenarios.
```

---

## 9. Design System Alignment

### Template (follow-up prompt for design system mapping)

```
Map the wireframe components to our design system:

**Design System:** [Name — e.g., "Material Design 3," "Ant Design," "Custom"]

For each wireframe element:
1. Identify the closest matching design system component.
2. Note required component properties/variants (e.g., size="large", variant="outlined").
3. Flag any gaps — elements that need a new component or a variant of an existing one.
4. Suggest component composition where multiple primitives combine
   (e.g., "Card > CardHeader + DataTable + CardFooter").
```

---

## Usage Guidelines

1. **Start with the Requirement Brief** (Template 1) to structure your input.
2. **Select the appropriate wireframe template** (Templates 2–7) based on your task.
3. **Iterate** by describing changes in natural language — no need to rewrite the entire prompt.
4. **Add annotations** (Template 8) when the wireframe is ready for stakeholder review or developer handoff.
5. **Map to your design system** (Template 9) before moving to high-fidelity design tools.

### Prompt Engineering Tips

- **Be specific about structure, flexible about style.** Prescribe layout (grid, sidebar, card) but let Claude choose appropriate arrangement within those constraints.
- **Use "describe the wireframe" rather than "draw."** Claude produces detailed textual wireframe descriptions that can be converted to visual artifacts in Figma or similar tools.
- **Reference real component names.** If your design system uses specific terms (e.g., "AppBar," "DataGrid"), use those terms in your prompts.
- **Ask for rationale.** Adding "explain your design decisions" produces more thoughtful layouts and helps with stakeholder communication.
- **Iterate in small steps.** "Move the CTA above the fold" is more effective than re-describing the entire layout.
