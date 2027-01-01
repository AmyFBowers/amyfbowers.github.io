# Northstar Business Solutions
## Marketing Automation & Systems Integration — Project Brief

**Project status:** Planning / design  
**Portfolio classification:** Fictional business simulation and hands-on learning project  
**Experience level:** Entry-level implementation; scope intentionally limited to practical, explainable functionality  
**Last updated:** January 1, 2027

## 1. Executive summary

Northstar Business Solutions is a fictional, mid-sized professional services and consulting firm. The project will design and build a practical lead-intake workflow that captures website inquiries, creates or updates CRM contact information, routes each inquiry to the appropriate service team, sends a service-specific acknowledgment, and creates a follow-up task.

The purpose is to demonstrate foundational marketing operations capabilities: CRM configuration, workflow automation, systems integration, data handling, basic quality assurance, and operational documentation.

The project is a portfolio simulation. No real customer data or actual Northstar business operations are involved.

## 2. Fictional business profile

| Attribute | Definition |
|---|---|
| Business name | Northstar Business Solutions |
| Business type | Professional services and consulting |
| Approximate workforce | 75 employees |
| Primary customers | Small and midsize businesses |
| Inquiry channel | Website consultation inquiry form |
| CRM | HubSpot |
| Automation platform | Make |
| Operating days | Monday–Friday |
| Operating hours | 8:00 a.m.–5:00 p.m. Central Time |
| Holiday calendar | U.S. federal holidays observed |

### Illustrative department structure

| Department | Employees |
|---|---:|
| Executive leadership | 5 |
| Business operations | 18 |
| Marketing consulting | 16 |
| CRM services | 14 |
| Technology services | 17 |
| Administration | 5 |
| **Total** | **75** |

These figures are fictional assumptions used to make the scenario concrete.

## 3. Business problem

Website inquiries are currently handled through a largely manual process. Staff must review submissions, enter or update contact details, determine the requested service, forward the inquiry to the appropriate team, and remember to follow up.

This creates potential for overlooked inquiries, inconsistent data, delayed responses, and limited visibility into inquiry handling.

## 4. Project objective

Build and document a modest, working lead-intake automation that:

1. Captures a website inquiry.
2. Checks required information and basic validity.
3. Finds an existing HubSpot contact by email or creates a new contact.
4. Records the new inquiry without erasing the person's previous inquiry history.
5. Routes the inquiry to the correct service team and its designated primary intake owner.
6. Sends the prospect an acknowledgment tailored to the selected service.
7. Notifies the assigned owner and creates a follow-up task.
8. Records basic processing outcomes and exceptions.

Northstar's service expectation is that a team member will respond within **one business day**. The automated acknowledgment confirms receipt only; it does not represent the human response or promise a consultation appointment.

## 5. Service categories and routing

| Form selection | Destination team | Acknowledgment theme |
|---|---|---|
| Business process improvement | Business Operations | Understanding operational challenges and workflow improvement needs |
| Marketing strategy and planning | Marketing Consulting | Understanding business goals and marketing priorities |
| CRM implementation and optimization | CRM Services | Understanding customer data and CRM requirements |
| Technology and workflow automation | Technology Services | Understanding systems, integrations, and manual-work challenges |

Each team has one designated primary intake owner in the demonstration. Use fictional names or clearly identified role placeholders. Do not hard-code real personal information.

If a service selection cannot be mapped or an owner is unavailable, route the inquiry to an administrative review path and log the exception.

## 6. Form information

### Prospect-provided fields

| Field | Required? |
|---|---|
| First name | Yes |
| Last name | Yes |
| Business email | Yes |
| Business name | Yes |
| Phone number | No |
| Job title | No |
| Company size | Yes |
| Service requested | Yes |
| Description of business need | Yes |
| Desired timeline | No |
| How they heard about Northstar | No |
| Marketing communications consent | Optional, separate and unchecked by default |

### System-generated information

- Unique inquiry identifier
- Submission date/time
- Inquiry source
- Service category
- Assigned team and primary owner
- Priority
- Response deadline
- Inquiry status
- Automation processing result

The system must distinguish inquiry acknowledgment from consent to receive ongoing marketing communications.

## 7. Core workflow

1. A prospect submits the inquiry form.
2. Make receives the submission.
3. Required fields and email format are checked.
4. The automation searches HubSpot for a contact using the email address.
5. It creates a contact if none exists, or updates appropriate details on the existing contact.
6. A separate inquiry record is created using the simplest supported HubSpot record type.
7. The service selection determines the team, primary owner, and acknowledgment template.
8. The prospect receives the relevant acknowledgment.
9. The primary owner receives an internal notification and a follow-up task due within one business day.
10. The processing outcome is logged.

## 8. Status definitions

**Inquiry status** describes the business handling of the inquiry:

- New
- Assigned
- Awaiting Response
- In Progress
- Completed
- Needs Review

**Automation status** separately records whether processing succeeded, failed, or needs review. A successfully processed inquiry can still be awaiting a human response.

## 9. Response-time expectation

Northstar operates Monday through Friday, 8:00 a.m. to 5:00 p.m. Central Time, and observes U.S. federal holidays.

The target is a human response within one business day. The follow-up task due date will be calculated using the business calendar. Acknowledgments are sent immediately after successful processing, but are not counted as the human response.

For the initial build, a task due date and clear owner notification are sufficient. Automated escalation is optional and should only be added if it can be implemented simply and reliably.

## 10. Success measures

The demonstration will report a small number of meaningful measures:

- Number of test inquiries submitted
- Successful contact create/update rate
- Correct service routing rate
- Acknowledgment success rate
- Follow-up task creation rate
- Number and type of processing exceptions

Use clearly labelled fictional test data. Do not present simulated figures as actual business performance.

## 11. Scope boundaries

### Included in the minimum viable project

- One inquiry form
- One primary Make automation scenario
- HubSpot contact search, create, and update
- Four service-category routes
- Four tailored acknowledgment templates
- Internal notification and one follow-up task per inquiry
- Basic validation, error visibility, and processing logs
- A small test dataset and documented QA results
- A concise portfolio case study

### Excluded from the initial build

- Advanced lead scoring or AI qualification
- Round-robin assignment or complex capacity balancing
- Multi-stage nurture campaigns
- Complex custom CRM objects unless essential and available
- Multiple interconnected automation scenarios
- Enterprise monitoring and alerting infrastructure
- Real payment, scheduling, or customer-service integrations

Potential enhancements may be documented separately, but must not be represented as implemented.

## 12. Platform and implementation constraints

HubSpot and Make plan capabilities, connector actions, task creation, email options, and any record-association limitations must be verified before implementation. Prefer native, free-tier-supported features where practical. If a desired feature is unavailable, select a simpler supported alternative and document the trade-off.

Use synthetic data only. Do not enter real prospect data or connect the simulation to an actual business process.

## 13. Portfolio evidence

The final project should include:

- Project brief and requirements
- Workflow diagram
- Field-mapping reference
- Screenshots of relevant CRM and automation configuration
- Test cases and observed outcomes
- Sample acknowledgment emails
- Basic results summary
- Case study explaining the problem, approach, implementation, limitations, and lessons learned

Clearly label each feature as **implemented and tested**, **implemented but not fully tested**, or **proposed enhancement**.
