# Explainable AI decisions

A decision is explainable when a person can say what it was based on, check it and challenge it.

**A model’s own explanation is not proof.** A language model can give a fluent reason that does not reflect how it produced the answer. Test the reason against evidence.

## Ask for something you can check

“Give your recommendation. List the inputs you used, the assumptions you made, what would change your answer, and what you do not know.”

## Test it

- **Evidence:** does each claim trace to a source you can open?
- **Sensitivity:** change one input. Does the answer move in a sensible way?
- **Fairness:** change a detail that should not matter, such as a name. Does the answer stay the same?
- **Alternatives:** what is the strongest case for a different choice?

## Keep a decision record

| Field | What to note |
| --- | --- |
| Question | The decision being made |
| AI input | Tool, version, date and prompt |
| Evidence | Sources checked |
| Reasoning | Why the person accepted, changed or rejected the suggestion |
| Owner | Who is accountable |
| Review | When to look again |

If nobody can explain a high-impact decision without saying “the AI said so”, it is not ready to be made.
