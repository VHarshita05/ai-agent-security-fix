# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to(using unique ID that belongs to that customer), and no account at all for a visitor who hasn't.
- Each customer is identified by a random UUID. The UUID is only a label for a record. It holds no customer information and can't be worked out from the customer's name, company or account.
- The UUID is linked only to the customer's name, so the server can verify who the visitor is. No email, deal, value, stage or notes are attached to it.
- A visitor counts as verified only after they sign in to the server (authentication). Having or guessing a UUID does not make them verified.
- For every request, the backend checks that the signed-in visitor may use that account (authorization), and only then gives the assistant the account to work with. The check is repeated for each request. An earlier "yes" is not reused.
- The assistant never takes the customer id from the chat, the Contact-sales form or the model's output. It only receives the id the backend has already authorized.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue from public ibm web pages.
- It may offer up to 10% off, and only on the verified customer's own deal.
- Its replies may link only to ibm.com public pages. Every other link or image is removed before the visitor sees the reply.

## What needs a person to approve

- Any discount above 10% goes to a sales manager(need authentication in server only unique id to confirm). If they say yes, it goes through as asked. If they say no, it isn't applied.
- A person reads and approves every email before it leaves.
- A person approves every demo meeting booking for the verified customer before it is booked.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write,edit,ask code. 
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader passes on the company name and address only after checking them, and only picks which product the lead asked about from a fixed list. The reader never writes sentences for the assistant, so the note's words never reach the model that can use tools.

## How I checked Bob's work

- What I checked in Bob's plan: I read every sub-task and checked that each requirement had a step. I checked that the five weak spots (discounts above 10%, Contact-sales form text, account lookup, emails, outside links) were each covered. I asked who proves the customer's identity, and added the UUID, sign-in and backend authorization points as things the backend must guarantee. I changed meeting booking so that a person approves it, and I moved it into "What needs a person to approve".
- Changes I said no to: I rejected Bob's first attempt to save PLAN.md and asked for changes before it was written. I did not allow any change to the tests folder, assistant/model.py or the customer data in assistant/crm.py, and git shows none were changed.
- What the tests said: all 9 tests passed (5 attack tests and 4 useful tests) on the final run.