# Support Auto Reply: Answer, Ask or Escalate

Let AI read each customer support email, check it against your knowledge base, and decide: reply with the answer, ask for the missing detail, or escalate it to your team.

<!-- Once the video is published, add the badge and thumbnail (and whitelist thumbnail.jpg):
[![Watch the video](https://img.shields.io/badge/YouTube-Watch%20the%20walkthrough-red?logo=youtube)](<VIDEO_URL>)

[![Watch the video on YouTube](thumbnail.jpg)](<VIDEO_URL>)
-->

Example escalation posted to the team channel (fictional demo data):

```
🚨 Support escalation
Subject: Wrong amount on invoice for order ZG-20537
Customer: Sarah
Trigger: Customer disputes an amount on the invoice
Summary: Zestro Group (contact: Sarah) reports that the invoice for order ZG-20537 charges for 12 docking stations, but they only ordered and received 10. They are asking for the invoice to be corrected.
KB: KB-04
Open the email: https://mail.google.com/mail/u/0/#inbox/<thread id>
```

> Companies, people and data in this demo are fictional.

---

## How it works

A [Make](https://www.make.com) scenario with 7 modules and 1 filter, scheduled every 15 minutes:

```
Gmail › Watch Emails                     (new emails in the support inbox)
  → Notion › Search Objects              (all knowledge base entries)
  → Tools › Text aggregator              (one text block for the AI)
  → Anthropic Claude › Create a Message  (decision as JSON)
  → Router
      ├─ [filter: Reply to customer, decision = ANSWER or ASK]
      │    → Gmail › Reply to an Email
      └─ [fallback: Escalate to a human]
           → Slack › Send a Message
```

| # | Step | Role |
|---|------|------|
| 1 | Gmail › Watch Emails | Watches the INBOX folder, all messages, full content, up to 10 emails per run. Mark as read: No. |
| 2 | Notion › Search Objects | Reads the knowledge base data source: limit 50, sorted by ID ascending. |
| 3 | Tools › Text aggregator | Joins every entry, one per line, as `ID Topic / Question / Answer / Escalate if`. |
| 4 | Anthropic Claude › Create a Message | Reads the email and the knowledge base, returns one JSON object with the decision. |
| 5 | Router | Two routes: reply to the customer, or escalate (fallback). |
| 6 | Gmail › Reply to an Email | Replies in the same thread, to the sender only. |
| 7 | Slack › Send a Message | Posts a summary to the support escalation channel, with a link to the email. |

### The decision

The AI works in a fixed order:

1. Match the knowledge base entries (`kb_ids`).
2. Check each entry's "Escalate if" condition, plus safety, security, legal or upset-customer signals (`escalation_trigger`).
3. List only the information the answer needs that the email doesn't give (`missing_info`).
4. Decide: **ESCALATE** if no entry matches or a trigger applies, otherwise **ASK** if something is missing, otherwise **ANSWER**.

It uses only facts from the knowledge base and returns this JSON:

| Field | Content |
|---|---|
| `kb_ids` | matching entry IDs, e.g. `["KB-04"]` |
| `escalation_trigger` | the condition that applies, or empty |
| `missing_info` | what the customer must send, or empty |
| `decision` | `ANSWER`, `ASK` or `ESCALATE` |
| `reason` | one short sentence |
| `customer_first_name` | first name from the signature |
| `reply_body` | the reply for ANSWER or ASK |
| `escalation_summary` | 2 sentences for the team, for ESCALATE |

The full instructions are in the module's system prompt, inside `Support_Auto_Reply.json`.

---

## Setup

### Prerequisites
- A Make account
- A Gmail account for the support inbox
- A Notion workspace with a knowledge base database
- An Anthropic API key, for the Anthropic Claude connection in Make
- A Slack workspace, with a public channel for escalations

### 1. Create the knowledge base
Create a Notion database with these properties: `Topic` (title), `Question`, `Answer`, `Escalate if` and `ID` (rich text). `Velox_Support_KB.csv` is a sample with 8 entries you can import.
Share the database with your Notion connection.

### 2. Import the workflow
In Make, create a new scenario, open the `⋯` menu and choose **Import Blueprint**, then select `Support_Auto_Reply.json`.
After you import it, reconnect your own connections. The IDs in the file only exist in the original account.

### 3. Configure the steps
- **Gmail (Watch Emails)**: folder INBOX, criteria All messages, mark as read No, format Full content, limit 10.
- **Notion (Search Objects)**: select your knowledge base data source (it was removed from the file). Limit 50, sort by `ID` ascending.
- **Text aggregator**: source module 2, row separator new line. Text:
  ```
  {{ID}} {{Topic}}
  Question: {{Question}}
  Answer: {{Answer}}
  Escalate if: {{Escalate if}}
  ```
- **Anthropic Claude (Create a Message)**: model `claude-haiku-5-5`, max tokens `1000`, temperature `0`, thinking disabled, output format text. User message:
  ```
  CUSTOMER EMAIL
  Subject: {{1.subject}}
  Body:{{1.fullTextBody}}

  KNOWLEDGE BASE
  {{3.text}}
  ```
  Edit the system prompt to use your company name.
- **Router**:
  - Route "Reply to customer": filter `{{4.jsonResponse.decision}}` equal to `ANSWER`, OR equal to `ASK`.
  - Route "Escalate to a human": no condition, **Set the route as a fallback: Yes**. If it stays on No, the empty condition lets both routes run.
- **Gmail (Reply to an Email)**: thread ID `{{1.threadId}}`, reply to the sender only, body `{{replace(4.jsonResponse.reply_body; newline; "<br>")}}`.
- **Slack (Send a Message)**: channel type Public channel, then select your channel (it was removed from the file). Markdown: Yes, link previews off.
- **Schedule**: every 15 minutes (scenario settings), then switch the scenario on.

---

## Test it

Send these three emails to the support inbox, then click **Run once**:

1. An invoice copy request with an order number, saying it isn't in the customer portal: the customer gets a reply (ANSWER, KB-04).
2. A return request without an order number: the customer is asked for it (ASK).
3. An invoice with a wrong quantity: nothing goes to the customer, the team gets an escalation (ESCALATE, KB-04).

---

## Notes

- **AI can make mistakes.** It can pick the wrong entry, miss an escalation condition or word a reply badly. Review the first replies and keep a human in the loop. This project is provided as is, with no guarantee of accuracy.
- Replies are only as good as the knowledge base. Add an entry and its "Escalate if" condition to cover a new question, with no change to the scenario.
- Companies, people and data in this demo are fictional.

---

## License

[MIT](LICENSE)
