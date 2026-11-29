# AI Feedback Reply Agent (Zapier + LLM)

A small no-code AI agent that reads customer feedback from a Google Form, writes a polite reply with an AI model, and saves it as a Gmail draft for a person to review before sending.

**Demo video:**
https://drive.google.com/file/d/1LnJr1kLQEvIJw4vpxIGk3OXnMPoEjIdJ/view?usp=sharing

## The problem
Replying to every piece of customer feedback by hand is slow. Many replies follow the same pattern: thank the customer, apologise if they were unhappy, and say someone will follow up.

## How it works
1. **Trigger:** A customer submits a Google Form (name, email, comments).
2. **AI step (AI by Zapier):** The comments are sent to an AI model with a prompt that returns one clean field, `Reply Message`.
3. **Action (Gmail, Create Draft):** A draft is created, addressed to the customer's email, with their name in the greeting and the AI reply in the body.

A person always reviews the draft before it is sent. The agent never sends email on its own.

## Tools used
- Google Forms and Google Sheets (form responses)
- Zapier (workflow) with AI by Zapier (language model step)
- Gmail (draft creation)

## Prompt used
> You are a customer support assistant. Write a polite reply in 2 to 3 sentences to this feedback. Thank them, apologise if they were unhappy, and say a team member will follow up. Do not promise refunds or invent facts. Feedback: {customer comments}

## Safety choices
- Drafts only, so there is human review before anything is sent.
- The prompt tells the model not to promise refunds or invent facts.

## What I tested
Several form submissions with positive and negative feedback. Each run created a draft with the right name, recipient and a matching reply (see screenshots).

## Limitations and next steps
- Built as a demo on Zapier's trial plan, so it may not stay live after the trial.
- Add WhatsApp as a channel.
- Add Arabic and English replies.
- Connect a company knowledge base (RAG) so replies can include real facts such as opening hours and policies.
- Log every reply and its status to a Google Sheet for tracking.

## Screenshots
<img width="533" height="602" alt="Screenshot 2026-11-27 130307" src="https://github.com/user-attachments/assets/d236cdc3-4207-4cc5-babc-ff1c1560f98e" />
<img width="1606" height="766" alt="Screenshot 2026-11-27 130341" src="https://github.com/user-attachments/assets/11163890-e127-46ac-9e28-fd4ec7fa155d" />
<img width="1117" height="216" alt="Screenshot 2026-11-27 130357" src="https://github.com/user-attachments/assets/b617036f-9392-4d3d-b868-fd7531637d2f" />

## Author
Jenish Godson | AI & Data Science graduate, Dubai
godson1814@gmail.com | https://www.linkedin.com/in/jenish-godson-1814ga/      

