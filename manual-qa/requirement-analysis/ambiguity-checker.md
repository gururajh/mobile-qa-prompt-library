# Mobile Requirement Ambiguity Checker

## Description
Catch defects before code is written. This prompt analyzes mobile user stories for missing edge cases, platform-specific ambiguities, and unstated assumptions.

## Stage: 1 - Requirement Analysis
## Difficulty: Medium
## Tags: #requirements #analysis #mobile #pre-dev

---

## The COPILOT Prompt

> **C - Context**: You are reviewing requirements for a [MOBILE_APP_TYPE] built on [TECH_STACK].
>
> **O - Objective**: Identify logic gaps, technical ambiguities, and missing mobile-specific edge cases (e.g., offline behavior, permissions, interruptions).
>
> **P - Persona**: Senior Product Quality Analyst with a "Shift-Left" mindset.
>
> **I - Input**: [USER_STORY_AND_AC_TEXT]
>
> **L - Logic Boundaries**: Focus strictly on the provided text. Do not invent features, but highlight where the current text is "underspecified" or "conflicting". Consider iOS vs Android differences if relevant.
>
> **O - Output Format**: 
> 1. **Ambiguity List**: Bullet points of unclear statements.
> 2. **Missing Edge Cases**: Scenarios the requirement failed to address.
> 3. **Clarification Questions**: A prioritized list of questions for the Product Owner.
>
> **T - Traceability**: Map every finding back to the specific line or Acceptance Criteria (AC) ID in the input.

---

## Tips for Success
- Use this prompt during **Amigo Sessions** or **Sprint Refinement**.
- Mention if the app has a strictly "Native" or "Hybrid" architecture for better technical context.
