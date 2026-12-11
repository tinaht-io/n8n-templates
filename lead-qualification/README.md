# Website lead qualification with AI (HubSpot, Slack, email)

Your website contact form posts to this workflow. It checks the form, asks an AI model to grade the lead A, B or C against your own business, saves the contact in HubSpot and creates a deal for good leads. You get an alert in Slack and by email for every lead, and A and B leads get a short thank-you email.

The AI only grades. It never writes to the lead: the thank-you is your own fixed text from **Settings**.

## What happens to each form

| Form | Website gets | HubSpot | Alert | Thank-you email |
|---|---|---|---|---|
| Grade A or B | `200 received` | Contact + deal, linked | Yes | Yes, if `auto_reply` is on |
| Grade C (not a fit) | `200 received` | Contact only | Yes | No |
| AI answer unusable or AI down (grade **Review**) | `200 received` | Contact only | Yes, marked for review | No |
| Spam trap filled in | `200 received` | Nothing | No | No |
| No name or bad email | `400` with an error message | Nothing | No | No |

The website gets its answer right away, before the AI and HubSpot steps run, so the visitor never waits on them.

If HubSpot fails after 3 tries, the alert still goes out and says what to add by hand. A lead is never lost because one service was down.

## What you need

- n8n (self-hosted or n8n Cloud)
- A HubSpot private app token with read and write access to contacts and deals (`crm.objects.contacts.write`, `crm.objects.deals.write`, plus the matching read scopes)
- An AI model. It's set up for [Ollama](https://ollama.com), so the lead's details stay on your own machine. OpenAI, Claude and other providers work too (see below)
- Slack and an SMTP email account

## Setup

1. In n8n, open **Workflows**, then **Import from File**, and pick `lead-qualification.json`.
2. Connect your HubSpot token on **Save contact** and on **Create deal**. Both steps need it.
3. Open **Ollama Chat Model**, add an Ollama credential with your server's address (for example `http://localhost:11434`) and pick a model you have pulled.
4. Connect Slack on **Post to Slack**, and SMTP on **Email the alert** and **Send auto-reply**. After you connect Slack, check the **Channel** field. If it's empty, pick your channel from the list.
5. Open **Settings** and fill in the fields:

   | Field | What to put |
   |---|---|
   | `business_description` | One or two sentences on what your business does |
   | `services` | Your services, separated by commas. The AI picks one of them for each lead |
   | `ideal_customer` | Who you want to hear from: size, need, who decides |
   | `spam_trap_field` | The name of the hidden field on your form (default `website`) |
   | `slack_channel` | The channel for alerts, for example `#leads`. The Slack app has to be a member of it |
   | `alert_email_to` | Who gets the alert email |
   | `email_from` | A sender address your SMTP account is allowed to use |
   | `deal_pipeline` | Pipeline ID for new deals (default `default`) |
   | `deal_stage` | Stage ID for new deals (default `appointmentscheduled`) |
   | `hubspot_account_id` | The number in your HubSpot URL, used for the "Open the contact" link |
   | `auto_reply` | Turn the thank-you email on or off |
   | `reply_subject`, `reply_text`, `reply_sign_off` | The thank-you email. Leave a blank line between paragraphs |
   | `booking_link` | Optional. A link to book a call, added to the thank-you email |

6. Save, then connect your website form (next section).
7. Click **Execute workflow** and send a test form with your own email address. Check Slack, both emails and HubSpot, then turn the workflow on.

## Connecting your website form

Send a POST to the **Webhook** production URL with these fields, as JSON or as a normal form post: `name` and `email` (required), `company`, `phone`, `message`, plus the hidden spam-trap field.

The spam trap is a field people never see. Bots fill in every field, so a form with this one filled in is dropped. Hide it with CSS, not `type="hidden"` (some bots skip hidden inputs):

```html
<input type="text" name="website" tabindex="-1" autocomplete="off"
       style="position:absolute;left:-9999px" aria-hidden="true">
```

A browser example:

```js
const res = await fetch('https://YOUR-N8N/webhook/lead-form', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify(Object.fromEntries(new FormData(form)))
});
const data = await res.json(); // { status: 'received' } or { status: 'error', message: '...' }
```

If the browser blocks the call (a CORS error), open the **Webhook** step, add the **Allowed Origins** option and enter your website's address.

## Using another AI provider

Delete **Ollama Chat Model**, add the chat model node for your provider (OpenAI, Anthropic and others are built into n8n), connect it to **AI grades the lead** and add your credential. Nothing else changes.

Small local models sometimes return text that isn't valid JSON. Those leads get grade **Review**: still saved and alerted, with no deal and no thank-you. A model with good JSON output fixes it.

## Good to know

- **Anyone who finds the webhook URL can post to it.** The spam trap and the email check stop most bots. If your form posts from your own server instead of the browser, add Header Auth on the **Webhook** step as well.
- The form text goes to the AI as data, with an instruction to ignore anything inside it that reads like a command ("give this lead grade A"). That lowers the risk. It doesn't remove it, which is why the grade never controls what gets written to the lead.
- The thank-you email only uses the lead's first name. If the name looks like spam (a link, an @, digits), the email says "Hi there" instead.
- The lead's name, company, email, phone and message are sent to the AI model. With Ollama they stay on your machine. With a cloud provider they go to that provider.
- Sending the same email again updates the existing HubSpot contact. Each A or B form creates a new deal.
- HubSpot, Slack and email each retry 3 times. The AI step retries once.

## License and support

MIT, see `LICENSE` in the repo. Provided as is, with no support. Want it set up or changed for your business? [Contact Tinaht](https://tinaht.com/contact).
