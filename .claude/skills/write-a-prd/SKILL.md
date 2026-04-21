---
name: write-a-prd
description: Create a PRD through user interview, codebase exploration, and module design, then submit as a GitHub issue. Use when user wants to write a PRD, create a product requirements document, or plan a new feature.
---

This skill will be invoked when the user wants to create a PRD. You may skip steps if you don't consider them necessary.

1. **Guard:** If requirements context has already been gathered (e.g. by a prior planning phase), skip this step.
Ask the user for a long, detailed description of the problem they want to solve and any potential ideas for solutions.

2. Explore the repo to verify their assertions and understand the current state of the codebase.

3. **Guard:** If requirements context has already been gathered (e.g. by a prior planning phase), skip this step.
Interview the user relentlessly about every aspect of this plan until you reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

4. Identify the major architectural components you will need to build or modify to complete the implementation. Actively look for opportunities to extract deep modules that can be tested in isolation.

A deep module (as opposed to a shallow module) is one which encapsulates a lot of functionality in a simple, testable interface which rarely changes.

For each component, capture the technology choices, patterns, and rationale behind them. This output feeds the Architectural Decisions section of the PRD.

Check with the user that these components match their expectations. Check with the user which modules they want tests written for.

5. Once you have a complete understanding of the problem and solution, use the template below to write the PRD. The PRD should be submitted as a GitHub issue.

<prd-template>

## Overview & Goals

The problem the user is facing and the proposed solution, both from the user's perspective. State the high-level goals this feature or change aims to achieve.

## Architectural Decisions

A list of architectural and implementation decisions that were made. This can include:

- Technology choices and the rationale behind them
- Patterns adopted (and alternatives considered)
- The components/modules that will be built or modified
- The interfaces of those modules that will be modified
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

## Risks

Known risks with their severity (low / medium / high) and planned mitigation. For example:

- **[High]** Third-party API rate limits — mitigate with request queuing and exponential back-off.
- **[Medium]** Schema migration on large table — mitigate with staged rollout.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Functional Requirements

An explicit list of functional requirements derived from the user stories and architectural decisions. Each requirement should be concrete and verifiable.

## Non-Functional Requirements

Requirements that are not directly functional but affect quality and maintainability. Include:

- Which modules need tests and the test strategy for each
- Performance, scalability, or reliability expectations
- Security or compliance constraints
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Acceptance Criteria

Global, cross-cutting criteria that determine when the feature is complete. These are not per-issue but apply to the entire PRD. Include:

- What makes a good test (only test external behavior, not implementation details)
- Definition of done for the feature as a whole
- Quality gates (e.g. all tests pass, no regressions, documentation updated)

## Out of Scope

A description of the things that are out of scope for this PRD.

## Milestones

High-level delivery phases. Break the work into logical milestones that can be delivered and validated incrementally. For each milestone, briefly describe its scope and what is delivered at the end.

</prd-template>
