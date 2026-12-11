# n8n templates

Free n8n workflows from Tinaht Technology Services. Each folder holds the workflow file and a README with the setup steps. In n8n, open **Workflows**, then **Import from File**, pick the `.json` file and follow its README.

| Template | What it does | Needs |
|---|---|---|
| [Stale deal alert](stale-deal-alert/) | Every morning, lists the HubSpot deals with no activity for a set number of days, in Slack and by email | HubSpot, plus Slack or SMTP |
| [Weekly pipeline report (AI)](pipeline-report/) | Every Monday, sends pipeline totals plus an AI health check: rating, summary, stuck deals and actions | HubSpot, an AI model (Ollama or any n8n chat model), plus Slack or SMTP |
| [Website lead qualification (AI)](lead-qualification/) | Grades website form leads A, B or C with AI, saves them in HubSpot (deal for good leads), alerts you and sends a thank-you | A website form, HubSpot, an AI model (Ollama or any n8n chat model), Slack and SMTP |

More are added as they are cleaned up.

## Before you use one

- The files hold no keys, account IDs or email addresses. You connect your own accounts with n8n credentials.
- Run a workflow once by hand before you turn it on.

## License and support

MIT, see `LICENSE`. Free to use and change. Provided as is, with no support. Want a workflow built or set up for your business? [Contact us](https://tinaht.com/contact).
