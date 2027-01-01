# Northstar Business Solutions
## Technical Build Specification — Initial Version

**Status:** Draft for implementation planning  
**Build approach:** Minimum viable workflow; one primary Make scenario  
**Environment:** HubSpot and Make accounts to be confirmed

## 1. Architecture overview

**Website inquiry form → Make webhook → validation → HubSpot contact lookup/create/update → inquiry record → service router → tailored acknowledgment → owner notification and follow-up task → execution outcome log**

The initial implementation should use the fewest moving parts possible. A single Make scenario is the target. Do not introduce additional scenarios unless a platform limitation makes them necessary.

## 2. Components

| Component | Responsibility |
|---|---|
| Inquiry form | Collect prospect and service information |
| Make custom webhook | Receive form submissions |
| Make validation steps | Check required fields and normalize values |
| HubSpot CRM | Maintain contact information and inquiry history |
| Make router | Select one of four service paths |
| Email action | Send the matching acknowledgment |
| HubSpot task action | Create the follow-up task |
| Internal notification | Notify the designated primary owner |
| Make execution history / simple log | Help inspect success and failures |

The precise modules and supported actions will be confirmed against the connected account and current plan.

## 3. Proposed form payload

Example shape (all values are fictional):

~~~json
{
  "first_name": "Jordan",
  "last_name": "Taylor",
  "email": "jordan.taylor@example.com",
  "company_name": "Taylor & Associates",
  "phone": "",
  "job_title": "",
  "company_size": "2–10 employees",
  "service_requested": "CRM implementation and optimization",
  "business_need": "We need help organizing customer information and improving follow-up.",
  "desired_timeline": "Within one month",
  "lead_source": "Website",
  "marketing_consent": false,
  "submission_id": "NSB-EXAMPLE-0001",
  "submitted_at": "2027-01-01T10:00:00-06:00"
}
~~~

The form should require first name, last name, business email, business name, company size, service requested, and business need. Phone, job title, desired timeline, and lead source are optional. Marketing consent is optional and separate from the inquiry request.

## 4. Validation and normalization

Minimum checks:

- Required fields are present and not blank.
- Email has a valid basic email structure.
- Service selection matches one of the four allowed values.
- Text fields are trimmed to remove leading/trailing whitespace.
- Marketing consent is stored as an explicit true/false value.
- Invalid submissions do not trigger an acknowledgment or a follow-up task.

Do not imply that basic email-format validation proves an address exists or is deliverable.

## 5. Contact matching and updates

Use the prospect's email address as the initial contact lookup key.

- If no contact is found, create a contact.
- If one contact is found, update only appropriate contact fields.
- Preserve existing values when an optional incoming field is blank.
- Do not overwrite the person's inquiry history with the latest service request.
- If multiple matching records or an ambiguous result occurs, flag for review rather than guessing.

HubSpot contact properties should use standard fields where suitable. Add only a small number of custom properties where needed. Inquiry-specific details should be stored separately whenever the available account supports a simple record type.

## 6. Inquiry record approach

A person can submit multiple inquiries. Each submission therefore needs a unique inquiry identifier and its own history.

Before implementation, inspect the connected HubSpot plan and available CRM features. Choose the simplest supported approach in this order:

1. A supported standard record type (such as a ticket) with appropriate properties and contact association, if suitable and available.
2. A simple alternative record/log supported by the available account.
3. A clearly documented lightweight demonstration record if native CRM inquiry records are not available.

Do not assume custom objects are available. Do not add complex associations solely for architectural elegance.

Suggested inquiry fields:

- Inquiry ID
- Contact email / contact reference
- Submission timestamp
- Requested service
- Business need
- Desired timeline
- Lead source
- Assigned team
- Assigned primary owner
- Priority
- Response deadline
- Inquiry status
- Automation processing status

## 7. Service routing

Use a Make router with four straightforward branches:

| Service value | Team | Owner placeholder | Email template |
|---|---|---|---|
| Business process improvement | Business Operations | ops_primary | Operations acknowledgment |
| Marketing strategy and planning | Marketing Consulting | marketing_primary | Marketing acknowledgment |
| CRM implementation and optimization | CRM Services | crm_primary | CRM acknowledgment |
| Technology and workflow automation | Technology Services | technology_primary | Technology acknowledgment |

Replace placeholders with fictional demonstration owners or role-based internal addresses. If the selected service has no matching route or owner, use a review path and log the reason.

## 8. Acknowledgment behavior

Send one acknowledgment after successful validation and successful CRM processing. Tailor the message to the requested service.

Every message should:

- Address the prospect by first name.
- Confirm receipt of the inquiry.
- Refer to the requested service.
- Explain that the appropriate team will review it.
- State that a team member will respond within one business day.
- Avoid promising a specific meeting time or guaranteed outcome.

Inquiry acknowledgments are transactional responses to the submitted request. They must not enroll the prospect in ongoing marketing communications. Marketing consent remains separate.

## 9. Follow-up task and notification

For each successfully routed inquiry:

- Notify the designated primary owner.
- Create one follow-up task in HubSpot if supported by the account.
- Include the inquiry ID, prospect name, requested service, and a concise description.
- Set the due date to within one business day using the agreed operating calendar.
- Make the task easy to identify as a new website inquiry.

The one-business-day expectation applies to the human response. The automated acknowledgment is not the human response.

For the initial implementation, use a task due date and owner notification. Complex escalation logic is not required.

## 10. Idempotency and retry safeguards

Use a unique submission/inquiry ID where possible.

Before repeating a side-effecting action after a retry, check whether that inquiry has already been processed. The design should minimize duplicate inquiry records, follow-up tasks, and acknowledgment emails.

If the platform cannot reliably guarantee duplicate prevention in the chosen simple build, document the limitation and use a practical manual review safeguard. Do not claim full exactly-once processing unless it has been demonstrated.

## 11. Exception handling

| Condition | Expected behavior |
|---|---|
| Missing required data | Stop processing; log or flag the submission |
| Invalid email format | Do not send acknowledgment; flag for review |
| Unknown service value | Route to review path |
| No owner configured | Do not silently discard; flag for review |
| HubSpot unavailable | Allow safe retry where possible; record failure |
| Email action fails | Record failure and surface it to the responsible operator |
| Duplicate/retried submission | Check inquiry ID before repeating actions |
| Existing contact | Update appropriate fields and preserve inquiry history |

Start with the platform's native error handling and execution history. Do not build a separate monitoring platform.

## 12. Business calendar and due dates

Northstar's fictional service hours are Monday–Friday, 8:00 a.m.–5:00 p.m. Central Time, excluding U.S. federal holidays.

The follow-up task due date should represent one business day after submission, adjusted for weekends and the agreed holiday calendar. Confirm the date/time behavior supported by HubSpot and Make. If exact holiday-aware calculation is disproportionately complex for the portfolio build, use a clearly documented simplified business-day calculation and disclose its limitations.

## 13. Test plan

Use synthetic test records only.

| Test | Input / condition | Expected result |
|---|---|---|
| T01 | Valid operations inquiry | Contact handled, operations route, tailored acknowledgment, task created |
| T02 | Valid marketing inquiry | Marketing route and marketing acknowledgment |
| T03 | Valid CRM inquiry | CRM route and CRM acknowledgment |
| T04 | Valid technology inquiry | Technology route and technology acknowledgment |
| T05 | Existing contact submits new inquiry | Existing contact updated appropriately; new inquiry history retained |
| T06 | Missing required field | No acknowledgment or task; submission flagged |
| T07 | Invalid email format | No acknowledgment; submission flagged |
| T08 | Unknown service value | Review path; no incorrect team assignment |
| T09 | Owner placeholder missing | Exception logged and surfaced |
| T10 | Same inquiry retried | Duplicate side effects avoided where supported; limitation documented otherwise |

Capture actual test evidence. Mark each test as passed, failed, or not run. Do not fabricate results.

## 14. Basic reporting

Report only measures supported by captured test data:

- Total test submissions
- Successfully processed submissions
- Correctly routed submissions
- Acknowledgments successfully sent
- Follow-up tasks successfully created
- Exceptions by type

Clearly label all sample metrics as fictional test results.

## 15. Implementation phases

### Phase 1 — Account and feature verification
- Confirm access to HubSpot and Make.
- Inspect available plans and supported modules/actions.
- Select the simplest viable inquiry record approach.
- Confirm email and task options.

### Phase 2 — CRM and form setup
- Create or confirm the required contact properties.
- Build the inquiry form and field choices.
- Define fictional team-owner placeholders.

### Phase 3 — Core automation
- Create the Make webhook.
- Add validation and contact lookup.
- Add contact create/update behavior.
- Add inquiry record handling.
- Configure four service routes.
- Add acknowledgment, notification, and task actions.

### Phase 4 — Test and refine
- Run the test cases.
- Correct errors.
- Capture screenshots and execution evidence.
- Document known limitations.

### Phase 5 — Portfolio presentation
- Create workflow diagram and field map.
- Summarize implementation and results.
- Publish a case study that distinguishes tested functionality from proposed enhancements.

## 16. Scope control

The minimum viable implementation is complete when one valid test inquiry can be submitted, correctly processed, routed to the appropriate team, acknowledged with the correct service-specific message, and assigned a follow-up task, with enough evidence to verify the result.

Do not add advanced lead scoring, round-robin assignment, multi-stage nurture campaigns, complex custom objects, multiple interconnected scenarios, or enterprise monitoring to the initial build.
