# Stale deal alert for HubSpot (Slack + email)

Checks your open HubSpot deals every morning and sends one Slack message and one email with the deals that have had no activity for 7 days or more. You pick the number of days. If no deal is stale, nothing is sent.

## What you need

- n8n (self-hosted or n8n Cloud)
- A HubSpot private app token with read access to deals (`crm.objects.deals.read`)
- Slack, an SMTP email account, or both

## Setup

1. In n8n, open **Workflows**, then **Import from File**, and pick `stale-deal-alert.json`.
2. Open **Get all deals** and connect your HubSpot private app token.
3. Open **Post to Slack** and **Send email** and connect your accounts. Don't need one of them? Delete it.
4. Open **Settings** and fill in the fields:

   | Field | What to put |
   |---|---|
   | `stale_days` | Days with no activity before a deal counts as stale (default 7) |
   | `closed_stages` | Stage IDs to skip, separated by commas (default `closedwon,closedlost`) |
   | `slack_channel` | The channel to post in, for example `#sales`. The Slack app has to be a member of it |
   | `alert_email_to` | Who gets the email |
   | `alert_email_from` | A sender address your SMTP account is allowed to use |
   | `hubspot_account_id` | The number in your HubSpot URL, used for the "Review your pipeline" link |

5. Click **Execute workflow** once and check the message. Then turn the workflow on.

It runs every day at 9 AM in your n8n time zone. To change that, open **Every day at 9 AM**.

## Good to know

- "Activity" means the deal's last-modified date in HubSpot. Any change to the deal resets the count.
- Custom pipeline stages show their ID instead of a name. Add them to `stageNames` in **Find stale deals**.
- Deals with no name are skipped.
- HubSpot, Slack and email each retry 3 times before the run fails.

## License and support

MIT, see `LICENSE`. Provided as is, with no support. Want it set up or changed for your business? [Contact Tinaht](https://tinaht.com/contact).
