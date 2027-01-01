# AI Output Privacy Review Pack

Free, MIT-licensed Agent Skills (SKILL.md) for checking a text before it is shared.

## Contents

| Folder | What it is |
|---|---|
| [masked-text-privacy-review-pack/](masked-text-privacy-review-pack/) | Version 1.1.0. Two skills for a text that was already masked: one finds details that are still visible, and one suggests replacements and gives a Send or Hold decision. |

Related free skill: [AI Output Reviewer](https://github.com/daily-kevin/ai-output-reviewer-skill).

## Note on results

This pack asks the model to hide found values and suggest replacement text in a fixed format. In our small test with made-up data, it found 48 of 48 planted items and our free AI Output Reviewer found 47, which is almost the same. That is the only test in which this pack was measured directly. In a separate baseline test of 12 made-up cases, a model with no skill made the right send-or-hold call in 12 of 12 cases, and our free AI Output Reviewer also made the right call in 12 of 12 cases by majority vote. This pack was not part of that baseline test. You may not need this pack for that decision.

## License

MIT. See [LICENSE](LICENSE).
