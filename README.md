# Gmail AI Auto-Reply (n8n Workflow)

This repository contains an **n8n workflow** that connects Gmail with an AI agent (OpenAI) to:
1. Check for new Gmail messages.
2. Classify them into categories (course, doubts, sponsorship).
3. Automatically draft a respectful HTML reply.
4. Label the message in Gmail.
5. Save the reply as a draft.

---

## Workflow Overview
- **Trigger**: Gmail new email
- **AI Agent**: Uses OpenAI GPT to generate labels + draft reply
- **Actions**:
  - Apply label to message
  - Create Gmail draft reply

---

## How to Use
1. Import `Gmail AI Reply.json` into your [n8n](https://n8n.io) instance.
2. Set up Gmail OAuth2 credentials.
3. Add your OpenAI API key.
4. Activate the workflow.

---

## Example Draft Reply
```html
<p>Dear Student,</p>
<p>Thank you for reaching out with your query regarding mastering n8n...</p>
