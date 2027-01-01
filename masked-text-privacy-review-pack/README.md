# Masked Text Privacy Review Pack

Version: 1.1.0
Price: Free
License: MIT

Two skills that check a text you already masked before it goes outside your team.

| Skill | Question it answers |
|---|---|
| masked-text-privacy-check | Does the masked text still show a name, contact detail, ID number, account number, address, file name, partial mask or a combination of clues that identifies someone? |
| privacy-fix-and-send-decision | How should each flagged passage be rewritten, and can the text be sent? |

## How the skills fit together

1. Run masked-text-privacy-check on the masked text.
2. Run privacy-fix-and-send-decision with the masked text and the findings.
3. Apply the replacements, then run masked-text-privacy-check again.

Each skill works on its own. Each SKILL.md includes the severity levels it uses.

## Ground rules

- Never give the skills the unmasked original.
- The skills show only the first character of a found value.
- The final decision to send stays with a person.

## Note on results

This pack asks the model to hide found values and suggest replacement text in a fixed format. In our small test with made-up data, it found 48 of 48 planted items and our free AI Output Reviewer found 47, which is almost the same. That is the only test in which this pack was measured directly. In a separate baseline test of 12 made-up cases, a model with no skill made the right send-or-hold call in 12 of 12 cases, and our free AI Output Reviewer also made the right call in 12 of 12 cases by majority vote. This pack was not part of that baseline test. You may not need this pack for that decision.
