# Northstar — Form-to-CRM Field Mapping

**Status:** Proposed mapping for implementation.

## 1. Prospect and contact fields

| Form field | Proposed HubSpot property | Record | Required | Mapping notes |
|---|---|---|---|---|
| First name | First name | Contact | Yes | Trim whitespace |
| Last name | Last name | Contact | Yes | Trim whitespace |
| Business email | Email | Contact | Yes | Normalize case and validate basic format |
| Business name | Company name | Contact | Yes | Preserve existing value if incoming optional update is blank |
| Phone number | Phone number | Contact | No | Do not erase an existing value with a blank submission |
| Job title | Job title | Contact | No | Do not erase an existing value with a blank submission |
| Company size | Company size, if suitable property available | Contact | Yes | Use a compatible standard or simple custom property |

## 2. Inquiry-specific fields

Store these with a supported inquiry record type, such as a ticket if suitable and available, or a simple documented inquiry log.

| Form field / system value | Proposed inquiry property | Required |
|---|---|---|
| Submission ID | Inquiry ID | Yes |
| Submitted at | Submission date/time | Yes |
| Service requested | Requested service | Yes |
| Description of business need | Inquiry details | Yes |
| Desired timeline | Desired timeline | No |
| How they heard about Northstar | Inquiry source detail | No |
| Form channel | Inquiry source | Yes |
| Assigned team | Assigned team | Yes |
| Primary owner | Assigned owner | Yes |
| Priority | Inquiry priority | Yes |
| Response deadline | Response due date | Yes |
| Inquiry status | Inquiry status | Yes |
| Automation result | Processing status | Yes |

## 3. Consent handling

Marketing communications consent is optional and unchecked by default. Use the appropriate HubSpot marketing consent/subscription mechanism if available. Do not infer consent from inquiry submission. Confirm how the connected account records consent and its context before implementation.

## 4. Routing values

| Requested service | Assigned team | Owner placeholder |
|---|---|---|
| Business process improvement | Business Operations | ops_primary |
| Marketing strategy and planning | Marketing Consulting | marketing_primary |
| CRM implementation and optimization | CRM Services | crm_primary |
| Technology and workflow automation | Technology Services | technology_primary |

Owner placeholders are configuration labels, not actual HubSpot user IDs. Replace them with fictional demonstration owners or supported account users during setup.

## 5. Mapping rules

1. Trim leading and trailing whitespace from text fields.
2. Normalize email addresses for lookup.
3. Do not overwrite existing optional contact information with blank values.
4. Keep service, business need, timeline, and source details with the individual inquiry wherever possible.
5. If the available HubSpot plan does not support the proposed inquiry record approach, choose a simpler supported alternative and document it.
6. Do not assume a custom object is available.
7. Record the unique inquiry ID so retries can be recognized.

## 6. Open implementation checks

- Confirm exact HubSpot property names in the connected account.
- Confirm whether Company size has a suitable standard property.
- Confirm which simple record type can preserve multiple inquiries per contact.
- Confirm supported task creation and assignment actions.
- Confirm how marketing consent should be recorded in the connected HubSpot plan.

**This is a proposed mapping document. It must be reconciled with the actual HubSpot account before configuration.**
