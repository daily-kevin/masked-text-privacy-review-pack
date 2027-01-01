# Sample output: masked text privacy check

Expected result for examples/sample-input.md. Wording may differ by agent and model.

The Where column shows the location only. Lines are counted from the first sentence under the title. The found values are not repeated; the Found column shows only the first character.

---

**Do not send**

| # | Where | Type | Found (masked) | Suggested label | Severity |
|---|---|---|---|---|---|
| 1 | Line 2, follow-up call | Person | J*** | P3, or P1/P2 if it is the same person | Blocker |
| 2 | Line 2, after "Contact:" | Contact | j*** | [contact removed] | Blocker |
| 3 | Line 3, second sentence | Figures | 4*** | [amount removed] | Blocker |
| 4 | Line 4, end of sentence | Systems | r*** | [system removed] | Blocker |

**Label consistency:** P1 and P2 are used consistently. The unmasked name in finding 1 cannot be matched to P1 or P2 from the masked text, so it gets a new label unless the sender knows it is the same person.

**Not checked:** Attachments are not included in the pasted text.
