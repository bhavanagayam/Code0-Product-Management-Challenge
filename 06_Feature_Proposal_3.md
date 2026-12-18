# Feature Proposal 3: Change Impact Preview

## Problem statement
Before changing a function or module, developers may struggle to identify callers, dependent modules, related tests, and cross-repository effects.

## Target users
- Developers making changes in mature codebases
- Reviewers assessing pull requests
- Teams working across multiple repositories

## Proposed solution
Offer an impact preview for a selected symbol or planned change. Show known callers, dependencies, related tests, routes, and affected repositories where available. Include confidence and index freshness information.

## User workflow
1. Select a function, module, or file.
2. Choose “Preview impact.”
3. Review direct and indirect dependencies.
4. Open related tests and callers.
5. Use the preview to plan implementation and validation.

## Expected benefits
- Fewer missed dependencies
- Better test selection
- More informed code reviews

## Technical considerations and dependencies
- Build on the existing dependency graph and symbol references.
- Avoid implying that static analysis captures all runtime behavior.
- Handle dynamic imports, reflection, generated code, and incomplete indexing.
- Label direct relationships separately from inferred relationships.

## Validation
Measure whether developers identify relevant callers and tests more accurately and whether review rework decreases.
