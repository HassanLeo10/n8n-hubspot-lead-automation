# HubSpot Lead Automation (n8n)

An n8n workflow that takes leads from a web form, checks the email address, creates or updates the contact in HubSpot, and alerts the team in Slack.

## How it works

1. **Form** collects first name, last name, email, company and message.
2. **Email check** tests the address against a simple pattern.
3. **HubSpot** creates the contact, or updates it if the email already exists, so repeat submissions don't create duplicates.
4. **Slack** posts the lead's details to a channel.
5. **Invalid emails** stop the run with a clear error and never reach HubSpot.

The HubSpot and Slack steps retry automatically if they fail.

## Tested

| Test | Result |
|---|---|
| New lead with a valid email | Contact created and Slack alert sent |
| Same lead submitted again | Same contact ID returned, no duplicate |
| Email without an `@` | Run stopped, nothing sent to HubSpot or Slack |

## Setup

1. Import `HubSpot_Lead_Automation.json` into n8n.
2. In HubSpot, create a service key with these scopes: `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read`.
3. Create a Slack app with these bot scopes: `chat:write`, `chat:write.public`, `channels:read`.
4. Add both as credentials in n8n and select them in the matching nodes.
5. Replace `YOUR_SLACK_CHANNEL_ID`.
6. Optional: choose an error workflow in the workflow settings to get alerts when a live run fails.

## Known limit

The email check only confirms the format. It doesn't confirm that the inbox exists.

## Built with

n8n, HubSpot CRM, Slack

Portfolio project by Hassan Yousaf.
