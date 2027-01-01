# Northstar — Lead Intake Workflow Diagram

**Status:** Proposed design; not yet connected to live HubSpot or Make accounts.

```mermaid
flowchart TD
 A[Prospect submits website inquiry form] --> B[Make receives webhook]
 B --> C{Required fields and email valid?}
 C -- No --> X[Record exception for review]
 C -- Yes --> D[Search HubSpot contact by email]
 D --> E{Contact exists?}
 E -- No --> F[Create contact]
 E -- Yes --> G[Update appropriate contact fields]
 F --> H[Create inquiry record or supported inquiry log]
 G --> H
 H --> I{Which service was requested?}
 I -- Business process improvement --> J[Business Operations team]
 I -- Marketing strategy and planning --> K[Marketing Consulting team]
 I -- CRM implementation and optimization --> L[CRM Services team]
 I -- Technology and workflow automation --> M[Technology Services team]
 I -- Unknown or unmapped --> X
 J --> N[Select service-specific acknowledgment]
 K --> N
 L --> N
 M --> N
 N --> O[Send acknowledgment to prospect]
 O --> P[Notify primary team owner]
 P --> Q[Create HubSpot follow-up task]
 Q --> R[Record processing outcome]
```

## Workflow notes

1. The form submission is the trigger.
2. Make performs basic validation before creating or updating CRM data.
3. HubSpot contact matching uses the business email address.
4. Each submission receives a unique inquiry identifier. A returning contact should not lose their earlier inquiry history.
5. The service selection determines one of four routes.
6. The prospect receives an acknowledgment specific to the requested service.
7. The designated primary owner receives an internal notification and a follow-up task.
8. Exceptions are surfaced for human review.

## Design safeguards

- Do not send an acknowledgment if required data is invalid.
- Do not treat inquiry acknowledgment as marketing consent.
- Do not promise an appointment or claim a specialist has already reviewed the inquiry.
- Avoid duplicate tasks and messages when a submission is retried; document any platform limitation.
- Use only synthetic test data in the portfolio demonstration.

## Implementation status

All elements in this diagram are proposed. Mark individual steps implemented only after they are configured and successfully tested in the connected accounts.
