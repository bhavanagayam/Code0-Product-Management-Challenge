# Product Requirements Document (PRD)
## Feature: Source-Linked AI Answers

**Status:** Draft proposal  
**Owner:** Bhavana Gayam  
**Product:** Code0

## 1. Summary
Add verifiable source references to Code0 AI answers so developers can inspect the code behind important explanations.

## 2. Problem statement
Developers may receive useful AI explanations but still need to spend time locating the source and checking whether the answer is accurate. Without clear evidence, users may either over-trust or ignore the assistant.

## 3. Objectives
- Make important answer claims easier to verify.
- Reduce time spent locating relevant source code.
- Clearly distinguish indexed snapshot information from working-tree information.

### Non-goals
- Guarantee that every AI statement is correct.
- Replace code review, tests, or developer judgement.
- Expose inaccessible repository content.

## 4. Personas
**New contributor:** Needs to understand unfamiliar modules and verify explanations.  
**Experienced developer:** Wants fast evidence while debugging or reviewing.  
**Team lead:** Wants AI-assisted work to remain reviewable.

## 5. User stories
- As a developer, I want an answer to link to the relevant file and line so I can verify it.
- As a developer, I want to know whether a reference comes from the indexed snapshot or my working tree.
- As a user, I want a clear message when the source reference is stale or unavailable.
- As a reviewer, I want to inspect the evidence without manually searching the repository.

## 6. Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| FR1 | Display source references for supported code-related answer claims | Must |
| FR2 | Open the referenced file at the relevant location | Must |
| FR3 | Identify indexed snapshot versus working-tree source | Must |
| FR4 | Show a fallback when evidence is unavailable | Must |
| FR5 | Detect and communicate stale or missing references | Should |
| FR6 | Allow users to report an incorrect reference | Could |

## 7. Non-functional requirements
- Reference navigation should feel responsive.
- Do not send repository source files to an unintended service.
- Respect local workspace and organisation permissions.
- Provide accessible labels and keyboard navigation.
- Avoid presenting inferred relationships as confirmed facts.

## 8. User journey
1. Developer opens a repository in VS Code.
2. Developer asks Code0 a codebase question.
3. Code0 returns an explanation with source references.
4. Developer selects a reference.
5. VS Code opens the file at the relevant location.
6. Developer verifies the explanation and continues work.

## 9. Workflow diagram
```mermaid
flowchart TD
    A[Developer asks a code question] --> B[Code0 prepares an answer]
    B --> C{Evidence available?}
    C -->|Yes| D[Attach source references]
    C -->|No| E[Show answer with evidence unavailable notice]
    D --> F[Developer opens source location]
    F --> G[Developer verifies the claim]
    E --> H[Developer uses judgement and checks manually]
```

## 10. Wireframe
See `wireframes/source-linked-answer.md`.

## 11. Success metrics
- Source-reference click-through rate
- Median time from answer to source verification
- Percentage of references that open the correct location
- User-reported usefulness of evidence
- Stale or broken reference rate

Set numeric targets only after collecting a baseline.

## 12. Acceptance criteria
- Given a supported code answer with evidence, the UI displays a source reference.
- When the user selects a valid reference, the correct file and location open.
- When a reference is unavailable, the UI says so rather than inventing a location.
- The UI indicates whether the evidence comes from the indexed snapshot or working tree.
- Missing or stale references produce a clear fallback state.

## 13. Milestones
| Milestone | Scope | Exit criteria |
|---|---|---|
| M1: Discovery | Validate user problem and technical approach | User research and technical spike complete |
| M2: Prototype | Build answer/reference interaction | Usability test completed |
| M3: MVP | Add references for supported answer types | Acceptance criteria pass |
| M4: Beta | Test on varied repositories | Reliability and feedback reviewed |
| M5: Release | Documentation and rollout | Support and monitoring ready |

## 14. Risks and mitigations
- **Stale index:** Display commit/index freshness and provide a refresh path.
- **False precision:** Only show line references when evidence is available.
- **Large answers:** Prioritise references for key claims and allow expansion.
- **Privacy:** Follow existing repository access and data-handling rules.

## 15. Open questions
- Which answer types can reliably provide source references in the first release?
- Should references be attached per paragraph or per claim?
- How should references behave when a file changes during a conversation?
