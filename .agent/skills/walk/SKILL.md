---
name: walk
description: Use when the user invokes `/walk`, or asks to take an explanation, a list of decisions, review findings or steps they must do themselves one item at a time.
tier: core
triggers: [walk, walkthrough, one by one, step by step, walk the decisions, walk the findings]
---

# Walk

Take the user through a list one item per turn, at the user's pace. Each item is one of four
kinds, and its kind sets what the user is asked for.

## When to Use

- The user invokes `/walk` or asks to take the items one at a time.
- The latest answer left the user several decisions, findings or steps to do, and the user wants
  them in turn.

## Item kinds

| Kind | Pose | The user replies |
| --- | --- | --- |
| Decision | The question in one sentence, what the answer changes, the realistic options with one consequence each, and the default with its reason in one line. When no option is a clear default, say so and why. | An option. |
| Finding | What is wrong and where, and the recommended response with its reason in one line. `fix` changes the code, `decline` closes the finding as not worth fixing, `leave` keeps it open and undecided. | `fix`, `decline` or `leave`. |
| User step | The one instruction, with exact commands, paths or values. | `done`, `stuck` or `skip`. |
| Point | The point in plain language, plus its practical consequence when one exists. | `next`. |

An item that asks the user to choose how to fix something is a finding. An item that asks for a
choice with no fix attached is a decision.

## Approach

1. Take the items from the latest relevant answer unless the user supplies another list. Keep each
   item's meaning. If no items are identifiable, ask which list to walk.
2. Give each item a kind. A decision that is local and reversible and has a clear default is a
   default taken. List the defaults taken once at the start, each with its default in one line,
   and act on them under step 6. Walk one only if the user asks.
3. State how many items will be walked, by kind. Then pose the first item only.
4. Pose exactly one item per turn, in the original order unless the user changes it. For a
   decision or a finding, use the host's question tool when it has one, and put the whole item
   inside the question so it stands on its own. Without one, letter the options and end with
   `Reply with a letter.` End a user step with `Reply done, stuck or skip.` End a point with
   `Say next when you're ready.`, except the last item (step 9).
5. If the user asks for more on the current item, explain it in plain language. Decide nothing and
   record nothing. Then pose the same item again.
6. An answer authorizes the action it selects: `fix` authorizes the edit the finding describes,
   and an option that names an edit authorizes that edit. Carry it out only when it is local and
   reversible, such as an edit in the working tree, and say in one line what changed. Anything
   else follows `pattern-external-mutation.md` and `git-protocol.md`: record it and wait for the
   user's explicit go-ahead. A recorded answer is not that go-ahead.
7. On `done`, `next` or an answer, go to the next item. On `skip`, leave the item unanswered and
   go on. On `stuck`, help with what blocks the step (explain it, or find the command or value),
   then pose the same step again. Never do a user step for the user.
8. If the items came from a file the user named, write each answer as one line next to its item in
   that file. Otherwise keep the answers in the conversation.
9. End the walk after the last reply, or in the same turn as a final point. Give a summary of the
   answers, the findings fixed, declined and left, the actions taken, the actions waiting on a
   go-ahead, the steps done, skipped or stuck, and the defaults taken. Do not ask for another
   cue. If the user later says `next`, state briefly that the walk is complete.

## Definition of Done

- [ ] One item is posed per turn, in the original order unless the user changed it, with its
      meaning preserved.
- [ ] Each item carries the parts its kind requires.
- [ ] Defaults taken are listed once at the start and not walked.
- [ ] Every edit was authorized by an answer or a default taken, and was local and reversible.
      Every other action is listed as waiting.
- [ ] No user step was done for the user.
- [ ] A named source file got one line per answer, plus only the fixes its findings authorized.
- [ ] The user controls each advance, and the walk ends with the summary and no further cue.

## Evidence and Provenance

T3 direct kit-owner request. Producer: staff · GPT-5.
Item kinds added 2026-11-28: T3 direct kit-owner request; evidence kind is engineering judgment.
Producer: Claude Opus 5.5. No forward test was run, so runtime behavior is unverified.

## What we deliberately did NOT do

We did not advance through later items without the user's cue.
We did not do a user step for the user, or carry out a non-local action because an answer was
recorded.
