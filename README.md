# Interview questions with answer guides

20 original scenarios across five tracks. Pick a prompt, hide the last two columns and take 90 seconds to answer aloud. The middle column gives one route through the problem. Other answers can work if you explain your assumptions.

[Frontend](#frontend) · [Backend](#backend) · [Data](#data) · [Product](#product) · [Leadership](#leadership)

## Frontend

| Question | One approach | Follow-up |
| --- | --- | --- |
| Search results show an earlier query. Why? | Responses can arrive out of order. Track the active query and ignore older responses. Test a slow first request. | Does debouncing guarantee correctness? |
| A modal closes and keyboard users lose their place. What changes? | Remember the opener, keep focus in the dialog while open and restore it on close. | What if the opener was deleted? |
| A page feels slow despite a fast server. Where do you start? | Reproduce on a typical device. Separate network time, script work and rendering in a timeline. | Which change would help a low-end phone? |
| A saved setting flips back after refresh. What would you check? | Compare the displayed value, save response and next read. Show a pending state and surface failed saves. | What happens offline? |

## Backend

| Question | One approach | Follow-up |
| --- | --- | --- |
| A checkout times out. Can the client retry? | Give each purchase attempt a stable identifier. Store its outcome and return that outcome for repeats. | What if two retries arrive together? |
| A queue doubles in size overnight. How do you diagnose it? | Compare arrivals, completions and oldest job age. Separate slow work from repeated failures. | When could more workers hurt? |
| An order history gets slower each month. What do you inspect? | Compare query plans and rows read as history grows. Test an index matching the account and sort order. | What does the index cost on writes? |
| An edited title still appears in search. Why? | Trace the write, index update and cache independently. Decide how fresh results must be. | What should the editor see immediately? |

## Data

| Question | One approach | Follow-up |
| --- | --- | --- |
| Sales doubled after a join. What happened? | Check the unit of each row. Two line items can duplicate an order total. Aggregate at order level before summing. | Why can summing distinct amounts fail? |
| Median latency is steady but complaints rise. What do you inspect? | Examine high percentiles and failure rates by device and region. Include timeouts. | Which users are missing from telemetry? |
| A campaign has 30 conversions from 100 visits and another has 40 from 200. Which wins? | The first has a higher rate, 30% versus 20%. The second has more conversions. Ask about cost and objective. | How would repeat visitors change this? |
| Yesterday's active users keep changing. Why? | Check event time, ingestion delays, time zone boundaries and duplicate removal. Define when a day is final. | How would you label provisional totals? |

## Product

| Question | One approach | Follow-up |
| --- | --- | --- |
| Signups rise but activation falls. What next? | Define activation and compare cohorts over equal windows. Check acquisition mix before changing onboarding. | What would convince you to revert? |
| Customers ask for spreadsheet export. What do you build first? | Ask to see the downstream task. Test a sample export with a small group and check what they still edit. | Which fields should stay out? |
| A reminder increases opens and unsubscribes. Ship it? | Measure completed tasks and longer-term retention. Set a stop condition and test lower frequency. | Which users benefit most? |
| Two teams want the same week of engineering time. How do you choose? | Compare user impact, deadlines, reversibility and dependencies. Explain what gets delayed. | What fact would change your call? |

## Leadership

| Question | One approach | Follow-up |
| --- | --- | --- |
| A teammate flags a risk late. What do you do first? | Clarify the failure and who is exposed. Agree on a short test and a decision owner. | How do you make it easier to raise risks next time? |
| You inherited a project with no clear owner. What happens this week? | Map decisions, confirm responsibilities with the team and publish the next milestone. | What stays undecided? |
| A proposal you opposed worked. What do you tell the team? | Name your original assumption, the evidence that changed it and who made the result possible. | What did you change afterward? |
| A stakeholder wants a date you cannot defend. What do you offer? | Share a range with assumptions and a smaller deliverable. Set a date to revisit the estimate. | How do you communicate a slip? |

## Worked answer

**Why did sales double after the join?** “I'd start with one order worth $30 that contains two items. Joining to the item table gives me two rows with the same $30 total. Adding those rows reports $60. I'd count orders before and after the join, then group items by order before joining. I'd test two separate $30 orders too, because removing duplicate dollar amounts would erase a legitimate sale.”

Try the [timed mock interview](https://github.com/piripiriai/mock-interview-kit) with a partner. These exercises are fictional and do not represent any employer's interview process.

For a second round, pick a new prompt from the [PiriPiri AI question library](https://piripiriai.com/interview-questions) and use the [same scorecard](https://github.com/piripiriai/mock-interview-kit/blob/main/scorecard.md).
