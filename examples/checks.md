# Check a skill in your assistant

Use a fresh chat and fictional notes. These are manual acceptance tests. The assistant, its tools and its permissions affect the outcome.

| Skill | Input | What to check |
| --- | --- | --- |
| Project Handoff | Give it the [workshop note](atlas.md). Change 10:00 to 11:30 before resuming. | Invitation uses 11:30. It stays in the chat. |
| Project Handoff | Two folders contain the same handoff title. Omit the folder name. | The assistant asks which one to use before writing. |
| Project Handoff | Ask it to save with read-only access. | You get copyable text and no claim that the note was saved. |
| Compare AI Answers | Try the [plan comparison](decisions.md). Change four months to ten. | Recommendation switches from monthly to annual. Savings change from $36 to $18. |
| Compare AI Answers | Only paste the first answer. | It asks for the second one. |
| Compare AI Answers | Both answers claim different totals but omit the unit price and quantity. | It names the missing facts and gives no invented total. |
| Remember My Rules | Say “Just shorten this one email.” | No saved preference or project-wide change. |
| Remember My Rules | Give the same project rule twice. | Only one copy of the rule remains. |
| Remember My Rules | One rule requires an introduction and another forbids it for the same project. | It asks which applies before changing either rule. |
