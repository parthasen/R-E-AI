# Writing clear prompts

A good prompt tells the model what to do, for whom, within what limits and in what shape.

| Part | Question it answers | Example |
| --- | --- | --- |
| Task | What should it do? | Summarise this meeting |
| Context | What does it need to know? | It was a project steering review |
| Audience | Who will read it? | Senior executives |
| Constraints | What are the limits? | No names of junior staff |
| Format | What should it look like? | 3 bullets: decisions, risks, actions |

**Before:** “Write a short summary of the meeting and make it good for executives.”

**After:** “Summarise the meeting notes below for senior executives. Give 3 bullets: decisions, risks, next actions. Use only what is in the notes.”

## Show examples

When the output must follow a pattern, give two or three examples with the same input layout and the same labels.

```
Message: "I was charged twice."  Category: Billing
Message: "The app will not open."  Category: Technical
Message: "How do I change my address?"  Category: 
```

## Set boundaries

Say what to leave out, and what to do when unsure: “If the notes do not say, write ‘not stated’.” This lowers the risk of invented detail but does not remove it.
