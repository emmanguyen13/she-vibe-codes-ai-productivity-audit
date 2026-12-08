# Example: Solopreneur Workflow

## Use case
A solopreneur receives enquiries and wants consistent draft replies without allowing AI to make promises or send messages without approval.

## Workflow card
**Name:** Enquiry-to-Reply Assistant

- **Outcome:** Clear, personalized draft reply with an appropriate next step.
- **Trigger:** A new enquiry is received.
- **Inputs:** Enquiry text with unnecessary personal details removed, current offer information, availability, pricing rules, and response boundaries.
- **Tools:** AI assistant and approved offer/pricing document.
- **Steps:** Owner removes sensitive details; AI classifies the enquiry; AI drafts using approved facts only; owner checks accuracy, tone, availability, and commitments; owner edits and sends manually.
- **Output:** Approved reply draft and suggested follow-up action.
- **Human decisions:** Pricing exceptions, discounts, refunds, commitments, eligibility, and sensitive replies.
- **Quality checklist:** Are prices current? Does it answer the question? Are there unsupported promises? Is the tone appropriate? Is the next step explicit?
- **Risk boundary:** Do not give AI autonomous authority to issue refunds, change prices, or make contractual commitments.

## Reusable prompt starter
"Draft a reply to this enquiry using only the offer details below. Do not invent pricing, dates, availability, outcomes, or guarantees. If a detail is missing, mark it as a question for me rather than guessing. Keep the response warm, clear, and specific. End with one appropriate next step. Do not send the message."

## Pilot measures
Enquiries processed; time to approved reply; drafts needing substantive correction; inaccurate offer details; follow-ups completed on time.
