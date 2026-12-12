# Clarify with choices

When something needs the owner's decision before the work can go on, **ask with choices**: the multiple-choice question tool (AskUserQuestion), not an open question at the end of a reply.

- **2–4 options a question**, each with a line on what happens if it's picked. The recommended one goes first, marked "(Recommended)".
- **Up to 4 questions at once.** Each must make sense on its own (the owner may see only the question box): say what you found that makes it a question.
- **In the owner's language** (reply-language.md); code and file names stay as they are.
- **Only what's the owner's call:** business and design choices, money (a paid service), production data, anything hard to undo. Don't ask what the code, the docs, a memory or a sensible default already answers: decide, then say what you chose.
- **Before building, not after:** gather the open points at the start of a task or a phase and ask them together.

**Why:** the owner, 12/12/26: "always mag ask ka ng may choices na usually ginagawa mo for clarifications if needed". Choices are quicker to answer than open questions, and they show the trade-offs.

**How to apply:** at the start of a task, list what's unclear and settle what the repo can answer. Put the rest in one AskUserQuestion call, with a recommended option where you have one. An "Other" answer binds as much as a picked option.
