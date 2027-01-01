# Sample input: privacy fix and send decision

All names, addresses and figures are invented.

---

Here is a masked client update and the findings of a privacy check. Write a safe replacement for each finding and tell me whether it can be sent to the outside partner.

---

**Client update (masked)**

P1 met the project lead of Client A on 12 January to review the pilot plan.
The follow-up call with Jordan Lee is set for 15 January. Contact: j.lee@example.com.
Client A approved the pilot scope. The contract value is 48,000 USD.
P2 will prepare the test data on the internal server rpt-prod-02.
Questions can go to P1.

## Findings from masked-text-privacy-check

| # | Where | Type | Severity |
|---|---|---|---|
| 1 | Line 2, follow-up call | Person | Blocker |
| 2 | Line 2, after "Contact:" | Contact | Blocker |
| 3 | Line 3, second sentence | Figures | Blocker |
| 4 | Line 4, end of sentence | Systems | Blocker |
