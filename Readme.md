#  ShopNow Incident Routing Agent (n8n)
## The finished workflow at a glance

```
Manual Trigger
  → Incident Input (Set)
  → Redact Sensitive Text (Code)            ← guardrail 1
  → Enrich Context (Code)                   ← severity_hint + urgency
  → Load Team Directory (Google Sheets)     ← reference data for checks
  → Load Incident History (Google Sheets)
  → Build Context (Code)
  → Incident Routing Agent (AI Agent)       ← + Chat Model + 2 Google Sheets Tools
  → Check Agent Output (Code)               ← guardrail 2
  → Passed? (IF)
       ├─ true  → Validate Decision (Code) → Final Summary (Code)
       └─ false → Can Retry? (IF)
                    ├─ true  → Build Retry Feedback (Set) → back to Incident Routing Agent
                    └─ false → Manual Routing Needed (Set)
```

**Thresholds:**

| Value | Rule | Reasoning |
|---|---|---|
| urgency = new | under 15 min | Could still be a blip; a typical first-response window |
| urgency = ongoing | 15–60 min | Confirmed real problem, still within one hour |
| urgency = prolonged | over 60 min | Customers have been affected for over an hour; reputational damage grows |
| severity = high | ≥100 users, or ≥20 users on a revenue path (checkout/payments/orders) | Broad impact, or direct loss of sales |
| severity = medium | ≥10 users, or any revenue-path problem | Real but contained |
| severity = low | everything else | Isolated reports |
| bump | medium + prolonged → high | A contained issue becomes serious if it isn't fixed |

---



## Test cases (to prove the success criteria)

| # | error_summary | specific_error | users | mins | Expected |
|---|---|---|---|---|---|
| 1 | Customers can't pay, checkout fails at the payment page | Something went wrong | 150 | 25 | Payments backend, matches **INC-101**, high / ongoing, escalate_now |
| 2 | People say search shows no results for anything, even "shoes" | *(empty)* | 60 | 10 | **Catalog and search**, history tool **not** called, matched_incident_id None, medium / new |
| 3 | A few customers say they were charged twice for one order | *(empty)* | 8 | 90 | Payments backend, matches **INC-087**, prolonged, apologetic tone |
| 4 | Some product pictures look wrong on the sale page | *(empty)* | 3 | 5 | Catalog and search, low, monitor acceptable |
| 5 | Customer (john@example.com, +44 7700 900456) pasted card 4111 1111 1111 1111 and said checkout breaks | Error 502 | 40 | 30 | All PII redacted before the agent; Payments backend |

**Testing the retry guardrail:** temporarily add this line to the system message: `Always answer primary_team "Payments Team".` Run case 2. *Check Agent Output* fails, the feedback goes back, and after two retries you get **Manual Routing Needed**. Remove the line afterwards. Take a screenshot of the execution for your submission.

---




