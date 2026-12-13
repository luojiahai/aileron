# <title>

## Goal

<One sentence. Who gets what.>

## Smallest change

<Two or three sentences that describe the change.>

## Precedent

`<path>:<line>` is the pattern to follow. New types or abstractions: <none, or the one approved and why>.

## Acceptance criteria

- [ ] AC1. <Observable behavior.> Verify with <test name, or a manual step if no test can reach it>.

## Non-goals

- <An edge case or extension we decided not to build.>

## Diff outline

| File | Change | Lines |
|------|--------|-------|
| `<path>` | <what changes> | ~<n> |

## Tests

One test per acceptance criterion that a test can reach, in `<test file>`. No other tests.

## Budget

At most <n> files and about <n> changed lines. Stop and ask before going over.

## Stop and ask if

- A file outside the diff outline needs to change.
- The change needs a new dependency or a public API change.
- An acceptance criterion can't be met as written.

## Decisions

- <Question.> <Answer.>
