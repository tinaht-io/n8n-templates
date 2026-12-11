# Weekly pipeline report for HubSpot with AI (Slack + email)

Every Monday morning this workflow reads your open HubSpot deals, adds up the numbers and asks an AI model for a short health check: a rating, a summary, the deals that look stuck and 2 or 3 actions for the week. The report goes to Slack and email.

The numbers (open deals, pipeline value, deals with a close date this month) come straight from HubSpot. The AI only writes the comments, and a deal it names as stuck has to exist in your pipeline.

## What you need

- n8n (self-hosted or n8n Cloud)
- A HubSpot private app token with read access to deals (`crm.objects.deals.read`)
- An AI model. It's set up for [Ollama](https://ollama.com), so your deal data stays on your own machine. OpenAI, Claude and other providers work too (see below)
- Slack, an SMTP email account, or both

## Setup

1. In n8n, open **Workflows**, then **Import from File**, and pick `pipeline-report.json`.
2. Open **Get all deals** and connect your HubSpot private app token.
3. Open **Ollama Chat Model**, add an Ollama credential with your server's address (for example `http://localhost:11434`) and pick a model you have pulled.
4. Open **Post to Slack** and **Send email** and connect your accounts. Don't need one of them? Delete it.
5. Open **Settings** and fill in the fields:

   | Field | What to put |
   |---|---|
   | `stale_days` | Days without a change before the AI may call a deal stuck (default 7) |
   | `closed_stages` | Stage IDs to leave out, separated by commas (default `closedwon,closedlost`) |
   | `slack_channel` | The channel to post in, for example `#sales`. The Slack app has to be a member of it |
   | `alert_email_to` | Who gets the email |
   | `alert_email_from` | A sender address your SMTP account is allowed to use |
   | `hubspot_account_id` | The number in your HubSpot URL, used for the "View your pipeline" link |

6. Click **Execute workflow** once and read the report. Then turn the workflow on.

It runs every Monday at 8 AM in your n8n time zone. To change that, open **Every Monday at 8 AM**.

## Using another AI provider

Delete **Ollama Chat Model**, add the chat model node for your provider (OpenAI, Anthropic and others are built into n8n), connect it to **AI health check** and add your credential. Nothing else changes.

Small local models sometimes return text that isn't valid JSON. When that happens the report still goes out with the numbers, and the rating shows "Not rated". A model with good JSON output fixes it.

## Good to know

- Your deal names, stages, amounts and dates are sent to the AI model. With Ollama they stay on your machine. With a cloud provider they go to that provider.
- Custom pipeline stages show their ID instead of a name. Add them to `stageNames` in **Summarize deals**.
- HubSpot, Slack and email each retry 3 times. The AI step retries once, and if it still fails the report goes out without the AI part.

## License and support

MIT, see `LICENSE` in the repo. Provided as is, with no support. Want it set up or changed for your business? [Contact Tinaht](https://tinaht.com/contact).
