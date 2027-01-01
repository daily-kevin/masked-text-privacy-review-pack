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

In a baseline test on 12 made-up cases, a model with no skill installed also judged Send or Hold correctly on all 12 cases. These skills help keep the output format consistent, such as showing found values only partly and suggesting rewritten passages. They are not shown to judge better than asking the model directly.
