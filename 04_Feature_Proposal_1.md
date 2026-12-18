# Feature Proposal 1: Source-Linked AI Answers

## Problem statement
When an AI assistant explains a codebase, developers need a fast way to check whether the explanation is supported by the actual code.

## Target users
- Developers joining an unfamiliar codebase
- Senior engineers reviewing AI-generated explanations
- Teams using coding agents

## Proposed solution
Show source references beside important statements in an AI answer. Each reference should open the relevant file and line range. Indicate when information comes from the indexed snapshot versus the current working tree.

## User workflow
1. Ask Code0 a question about a module or feature.
2. Read the answer with source references.
3. Select a reference to open the file at the relevant location.
4. Compare the explanation with the code and tests.
5. Mark a reference as helpful or report a mismatch.

## Expected benefits
- Faster verification
- Better trust calibration
- Easier debugging of incorrect explanations

## Technical considerations and dependencies
- Connect answer claims to indexed symbols/files and working-tree context.
- Handle stale line numbers and deleted files.
- Distinguish direct evidence from inferred explanation.
- Avoid exposing files the user cannot access.

## Risks and open questions
- How should Code0 display claims supported by multiple files?
- What is the fallback when no reliable source location exists?
- How should stale index references be presented?

## Validation
Test with developers completing code-understanding tasks. Compare verification time and the number of unsupported claims detected.
