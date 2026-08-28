# Wireframe Generation Process with Claude Design

**Jira Ticket:** CMTS-2653  
**Parent Epic:** CMTS-2648

---

## Overview

This document describes the step-by-step process for generating wireframes using Claude Design. It is intended as a repeatable guide for design and product teams.

---

## Process Workflow

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  1. Gather   │───▶│  2. Select   │───▶│  3. Generate │───▶│  4. Review   │───▶│  5. Refine   │
│ Requirements │    │   Prompt     │    │  Wireframe   │    │  & Annotate  │    │  & Export    │
└──────────────┘    │  Template    │    └──────────────┘    └──────────────┘    └──────────────┘
                    └──────────────┘
```

---

## Step 1: Gather Requirements

Before engaging Claude, compile the following inputs:

- **User story or feature description** — What problem does this screen solve?
- **Target platform** — Web (desktop/responsive), mobile (iOS/Android), or tablet.
- **Key user actions** — What must the user be able to do on this screen?
- **Content inventory** — What data, text, and media will appear?
- **Constraints** — Existing design system, brand guidelines, accessibility requirements.
- **Reference screens** — Links to competitors or internal screens for inspiration (optional).

**Output:** A structured requirement brief (use the template in `prompt-repository.md`, Section 1).

---

## Step 2: Select a Prompt Template

Choose the appropriate prompt template from the prompt repository:

| Scenario | Template |
|----------|----------|
| Single screen wireframe | `single-screen-wireframe` |
| Multi-screen flow | `multi-screen-flow` |
| Design variant exploration | `variant-exploration` |
| Component-level wireframe | `component-wireframe` |
| Responsive layout | `responsive-layout` |
| Redesign / before-and-after | `redesign-comparison` |

Customize the template with the specific requirements gathered in Step 1.

---

## Step 3: Generate the Wireframe

### 3a. Initial Generation

Submit the customized prompt to Claude. For best results:

- Be explicit about layout structure (e.g., "two-column layout with sidebar on the left").
- Specify component types (e.g., "data table with sortable headers," "card grid with 3 columns").
- Include hierarchy cues (e.g., "primary CTA should be visually prominent").
- State the fidelity level: "low-fidelity wireframe" for quick concepts, "mid-fidelity" for more detail.

### 3b. Multi-Screen Generation

For flows spanning multiple screens:

- Describe the full flow in one prompt for consistency.
- Number each screen explicitly.
- Describe navigation between screens (e.g., "tapping 'Continue' on screen 2 goes to screen 3").
- Request a flow diagram alongside the wireframes if needed.

### 3c. Variant Generation

For exploring multiple concepts:

- Ask for N distinct variants in a single prompt.
- Specify the dimension of variation (e.g., "vary the layout structure" vs. "vary the information hierarchy").
- Request a brief rationale for each variant.

---

## Step 4: Review & Annotate

### Review Checklist

- [ ] Layout matches the intended information hierarchy.
- [ ] All required user actions are represented.
- [ ] Navigation patterns are logical and consistent.
- [ ] Content areas have appropriate sizing for real content.
- [ ] Accessibility considerations are addressed (touch targets, contrast, reading order).
- [ ] Component choices align with the existing design system.

### Annotation

Ask Claude to annotate the wireframe with:

- Component names (matching design system naming).
- Interaction notes (hover states, click actions, transitions).
- Responsive behavior notes (how the layout adapts at breakpoints).
- Data source indicators (which fields are dynamic vs. static).

---

## Step 5: Refine & Export

### Iterative Refinement

Use follow-up prompts to refine:

- "Move the search bar above the filter panel."
- "Replace the card grid with a list view and add sort controls."
- "Add a sticky header with breadcrumb navigation."

Typically 1-3 refinement rounds are sufficient for stakeholder-ready output.

### Export Options

Once the wireframe is finalized:

1. **To Figma** — Use Claude-to-Figma workflows (via MCP or Code Connect) to push the wireframe into a Figma file for further design work.
2. **As documentation** — Include the wireframe description and annotations in a Confluence page or design spec.
3. **As code** — For simple layouts, generate a skeleton HTML/CSS implementation directly.

---

## Tips for Best Results

1. **Be specific about structure, flexible about style.** Claude performs best when given clear structural requirements but creative freedom for arrangement.
2. **Use design vocabulary.** Terms like "card component," "sticky navigation," "hero section," and "data table" produce more accurate results than vague descriptions.
3. **Include context.** Mention the application type, target audience, and use case — this helps Claude make appropriate design decisions.
4. **Iterate quickly.** Don't try to get the perfect wireframe in one prompt. Generate, review, refine.
5. **Leverage variants.** Ask for multiple approaches — the cost is minimal and the insights are valuable.
