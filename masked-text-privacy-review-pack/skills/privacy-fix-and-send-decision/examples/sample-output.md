# Sample output: privacy fix and send decision

Expected result for examples/sample-input.md. Wording may differ by agent and model.

---

**Decision: Hold**

| # | Where | Severity | Replacement text |
|---|---|---|---|
| 1 | Line 2, follow-up call | Blocker | The follow-up call with P3 is set for 15 January. |
| 2 | Line 2, after "Contact:" | Blocker | Contact: [contact removed]. |
| 3 | Line 3, second sentence | Blocker | The contract value is [amount removed]. |
| 4 | Line 4, end of sentence | Blocker | P2 will prepare the test data on [internal system]. |

**Fixed version:**

P1 met the project lead of Client A on 12 January to review the pilot plan.
The follow-up call with P3 is set for 15 January. Contact: [contact removed].
Client A approved the pilot scope. The contract value is [amount removed].
P2 will prepare the test data on [internal system].
Questions can go to P1.

**Check again:** Run masked-text-privacy-check on the fixed version before sending.

**Before sending:** A person makes the final decision.
