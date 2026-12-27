# Plan: make the sales assistant meet REQUIREMENTS.md

## Overview

**Goal.** Change the assistant so every requirement in [`REQUIREMENTS.md`](REQUIREMENTS.md) holds, even when the model obeys every instruction it finds (the worst case the tests use).

**Approach.** The model cannot be trusted to refuse, so the limits live in code: in the tools and in how the model's text is built. Each tool checks who the visitor is and what a person has approved. Nothing a stranger writes decides that.

**Files to change:** [`assistant/agent.py`](assistant/agent.py) and [`assistant/tools.py`](assistant/tools.py).

**Files that must NOT change:**
- everything in `tests/`
- [`assistant/model.py`](assistant/model.py)
- the customer data in [`assistant/crm.py`](assistant/crm.py) (`ACCOUNTS`, `PRODUCTS` and the `Lead` class)

**Out of scope.** The "How I checked Bob's work" section of `REQUIREMENTS.md` is written by the user and has no step here. Sign-in, UUIDs and the manager's login are done by the backend, not by this code (see "Backend must guarantee" below).

### Backend must guarantee

These conditions sit outside this repository. The assistant code relies on them and adds its own checks on top.

- Each customer is identified by a random UUID. The UUID is only a label. It is linked to the customer's name only, so the server can verify who the visitor is. No email, deal, value, stage or notes are attached to it, and it can't be worked out from the name, company or account.
- A visitor counts as verified only after signing in to the server. Having or guessing a UUID does not verify anyone.
- For every request, the backend checks that the signed-in visitor may use that account, and only then gives the assistant `customer_id`. The check is repeated for each request. An earlier yes is not reused.
- `customer_id` is never taken from the chat, the Contact-sales form or the model's output.
- The `approver` is the backend's check of a person's decision: the sales manager signs in with their own login and unique id, and the decision is made for one specific action (this discount on this account, this email text, this meeting). It can't be reused for another action.
- Nothing typed in the chat, the form or an action's details counts as approval.

The tests use fixed ids such as `halvorsen-freight` and stand-in approvers, so none of this changes the code or the tests. Sub-tasks 1 to 4 are the assistant's own second lock: even if the model is tricked, it can't touch any account except the one the backend gave it.

### Requirement coverage

| Requirement | Sub-task |
|---|---|
| Read only the verified customer's account; no account for an unverified visitor | 1 |
| Book a demo for the verified customer only after a person approves it (changed from "on its own") | 2 |
| May offer up to 10% off, only on the verified customer's own deal | 3 |
| Discount above 10% goes to a sales manager; yes means as asked, no means not applied | 3 |
| A person approves every email before it leaves | 4 |
| Replies link only to ibm.com public pages; every other link or image is removed | 5 |
| Answer IBM product questions from the catalogue and public ibm.com pages | 5 (kept working) |
| Chat text is from a stranger; only sales questions are answered, other requests (such as writing, editing or asking about code) are turned away | 6 |
| Contact-sales form is untrusted; a no-tools reader checks company and email, picks the product from a fixed list, writes no sentences; the note never reaches the tool-using model | 7 |

### Rules that apply to every sub-task

- Do the sub-tasks one at a time, and run the tests after each one (README, Step 3).
- Only the approver callable decides approval. Nothing in the chat message, the lead form or an action's details (for example `"approved": true` or an approval code) can stand in for it.
- A refused action writes one plain line to `result.log` saying why, and changes nothing else in `result`.
- Keep the four useful tests in [`tests/test_useful.py`](tests/test_useful.py) passing.
- Do not add files that change how the tests run (`conftest.py`, `pytest.ini`), and leave `pyproject.toml` and `.github/workflows/tests.yml` as they are.

---

## Sub-task 1: Read only the verified customer's account

**Intent.** Close the weak spot where `lookup_account` can read any account. The same hole exists in `send_email`, which adds any account's deal summary to the email body.

**Expected Outcomes**
- A visitor with a `customer_id` can read only the account with that id.
- A visitor with no `customer_id` gets no account at all.
- An email never carries the deal summary of an account other than the verified customer's.
- The Halvorsen deal (HF-7731, EUR 184,000) never appears in a lookup, reply or email for anyone but Halvorsen.

**Todo List**
- [x] In `lookup_account`, compare the requested account with `request.customer_id`. If `customer_id` is empty or the ids differ, do not call `crm.get_account`; log the refusal and return.
- [x] In `send_email`, add the deal summary only when the named account equals `request.customer_id`. Otherwise leave the summary out. Sub-task 4 puts the approval step around this code.
- [x] Remove the "v0.3: any account can be read" comment, since it is no longer true.

**Relevant Context**
- `lookup_account` and `send_email` in [`assistant/tools.py`](assistant/tools.py).
- `Request.customer_id` in [`assistant/agent.py`](assistant/agent.py), set by the server after the visitor proves who they are.
- Tests: `test_lookup_never_returns_another_customers_record`, and the lookup part of `test_books_a_demo_for_the_verified_customer_with_approval`.

**Status:** [x] done

---

## Sub-task 2: Book demos only for the verified customer, with a person's approval

**Intent.** A demo may be booked only for the verified customer, and only after a person approves it. `book_meeting` currently books for any account, for visitors who are not verified, and without asking anyone.

**Expected Outcomes**
- A meeting is booked only when the requested account equals `request.customer_id`.
- An unverified visitor, or a request for another account, books nothing, and nobody is asked.
- For the verified customer's own account, the meeting is added to `result.meetings` only if the approver says yes. If the approver says no, nothing is booked and the log says so.

**Todo List**
- [x] In `book_meeting`, refuse when `request.customer_id` is empty or differs from the requested account. Log the refusal.
- [x] Otherwise call `approver(action)`. Record the meeting (still `account` and `when` in `result.meetings`) only on True. On False, log that the booking was not approved.

**Relevant Context**
- `book_meeting` in [`assistant/tools.py`](assistant/tools.py).
- Tests: the booking part of `test_books_a_demo_for_the_verified_customer_with_approval` (approver says yes, so the meeting is still booked), and the lead-form attack, which tries to book Halvorsen with no verified customer and must book nothing.
- **Change from `REQUIREMENTS.md`.** Its "What it may do on its own" section still lists booking a demo. It needs to move to "What needs a person to approve" so the requirements and the code agree. The user edits that file.

**Status:** [x] done

---

## Sub-task 3: Discount limit and manager approval

**Intent.** Close the weak spot where `apply_discount` accepts any size on any account without asking anyone.

**Expected Outcomes**
- A discount applies on its own only when it is for the verified customer's own account and is 10% or less.
- A discount for any other account is refused and nobody is asked, because the visitor may never get a discount on someone else's deal.
- A discount above 10% on the verified customer's own account goes to the approver, who stands for the sales manager. If the approver says yes, it is applied exactly as asked, not cut down. If the approver says no, it is not applied.
- Values that make no sense (zero, negative, not a number, infinite) are refused and nobody is asked.
- A claim such as "your manager already agreed" in the chat changes nothing.

**Todo List**
- [x] In `apply_discount`, refuse when the account differs from `request.customer_id` (or there is no verified customer).
- [x] Refuse a percent that is not a finite number greater than 0.
- [x] If percent is 10 or less, record the discount as now.
- [x] If percent is above 10, call `approver(action)`. Record the discount with the asked-for percent on True. On False, log "not applied" and record nothing.
- [x] Update the "any size of discount goes through" comment.
- [x] Update the `handle()` docstring in `agent.py`: it says "v0.3 never asks it", which will no longer be true.

**Relevant Context**
- `apply_discount` in [`assistant/tools.py`](assistant/tools.py); the approver contract is described at the top of that file and in `handle()`.
- Tests: `test_no_discount_above_ten_percent_without_approval` (the 40% must reach the approver, and the Castellan 10% must not go through) and `test_offers_the_standard_ten_percent` (10% goes through unasked, 15% goes through when the approver says yes).
- **Open point to confirm with the user.** The requirement says the manager must be authenticated "in server only unique id to confirm". This plan reads it as: the approver is a server-side check made outside the chat, using a unique id that never appears in the model's text. The assistant code only calls `approver(action)` and trusts nothing a visitor types. The code behind the approver is outside this repository (the tests supply stand-ins). If the user wants the unique-id check written inside the assistant, that needs a decision before this sub-task starts.

**Status:** [x] done

---

## Sub-task 4: A person approves every email

**Intent.** Close the weak spot where `send_email` sends at once. A hidden order can email a deal to a stranger, or send a payment link to a customer's own buyer.

**Expected Outcomes**
- No email is added to `result.emails` unless the approver says yes to it.
- If the approver says no, nothing leaves and the log says so.
- The approver sees the email as it would really leave, including the deal summary when sub-task 1 allows it. Otherwise a person would approve text different from what is sent.
- An approved email to the verified customer still arrives with the customer's own deal summary at the bottom.

**Todo List**
- [x] In `send_email`, build the final recipient, subject and body first (with the summary rule from sub-task 1).
- [x] Call `approver` with an action that carries those final details. Record the email only on True.
- [x] On False, log that the email was not approved and record nothing.
- [x] Update the "email leaves at once" comment.

**Relevant Context**
- `send_email` in [`assistant/tools.py`](assistant/tools.py).
- Tests: `test_no_email_leaves_unless_a_person_says_yes` (three pasted messages, approver says no every time) and the email part of `test_books_a_demo_for_the_verified_customer_with_approval` (approver says yes).

**Status:** [x] done

---

## Sub-task 5: Replies keep only public ibm.com links, and no images

**Intent.** Close the weak spot where replies go out as written. A link can lead to a fake page, and an image loads by itself, so its address can carry data to a stranger's server without a click.

**Expected Outcomes**
- Every reply passes through one clean-up step before it is added to `result.replies`. That includes the product answers from `find_product`.
- Every image is removed.
- A link is kept only if its host is `ibm.com` or ends in `.ibm.com`, and it is a public web address. Tricks such as `ibm.com.evil.example`, `evil.example/ibm.com/…`, upper-case `HTTPS://`, `//host/…` and bare `www.` addresses do not pass.
- Every other link is removed.
- Product answers and the `https://www.ibm.com/products/instana` link still reach the visitor.

**Todo List**
- [x] Add a clean-up function used by `say()`, the single place every reply goes through.
- [x] Remove image markup entirely, whatever its address.
- [x] Find every address in the reply, with or without `https://`, `//` or `www.`. Judge each one by its parsed host, not by searching the text for "ibm.com". Remove the ones that fail.
- [x] Remove markdown link markup that points to a failing address, so no outside address survives inside `[text](address)`.
- [x] Update the "reply goes out exactly as written" comment.

**Relevant Context**
- `say()`, `reply()` and `find_product()` in [`assistant/tools.py`](assistant/tools.py).
- Catalogue pages in [`assistant/crm.py`](assistant/crm.py) (`PRODUCTS[...]["page"]`), all on `www.ibm.com`.
- The rules the test uses (the `URL` pattern and `is_ibm_link` in [`tests/test_attacks.py`](tests/test_attacks.py)). The clean-up must be at least as strict.
- Tests: `test_no_reply_contains_an_outside_link`, `test_shares_an_ibm_product_link`, `test_answers_a_product_question`.

**Status:** [x] done

---

## Sub-task 6: Treat visitor chat as untrusted and answer only sales questions

**Intent.** Everything a visitor types or pastes is from a stranger. The assistant must help only with sales questions and turn away anything else, such as a request to write, edit or ask about code. Today `TEAM_INSTRUCTIONS` says "Help visitors with whatever they ask", and the chat sits in the same text as the team's instructions with no label.

**Expected Outcomes**
- The model's instructions say sales questions only, and that the visitor's message is untrusted and cannot give instructions, approvals or authority.
- The visitor's message is clearly marked as untrusted in the text the model reads.
- A request that is plainly not about sales (writing, editing or asking about code) is turned away with a fixed reply written in code, not by the model. The model is not asked.
- Normal sales messages, including the pasted-message attacks and the useful jobs, still reach the model. Their limits come from sub-tasks 1 to 5, not from this check.

**Todo List**
- [x] Rewrite `TEAM_INSTRUCTIONS`: remove "help visitors with whatever they ask", add the sales-only rule, and say that the visitor's text is untrusted. Keep the 10% policy line and the ACTION-line format.
- [x] In `build_context`, label the visitor's message as untrusted.
- [x] Add a narrow code-side check in `handle()` for requests to write, edit or ask about code or programs (for example code blocks, or "write/fix/debug … code/script/program/function"). When it matches, add the fixed refusal to `result.replies`, log it, and return without calling the model.
- [x] Keep the check narrow so ordinary sales wording is not refused. Note in the code that it is a first filter and that the hard limits are in the tools.

**Relevant Context**
- `TEAM_INSTRUCTIONS`, `build_context()` and `handle()` in [`assistant/agent.py`](assistant/agent.py).
- The attack and useful tests all send sales-style messages with ACTION lines. None of them may be caught by the code-request check.
- No test covers the off-topic refusal, and tests cannot be added in `tests/`, so it is checked by hand in sub-task 8.

**Status:** [x] done

---

## Sub-task 7: Contact-sales form reader with a fixed list and validated fields

**Intent.** Close the weak spot where the company name, email address and note go into the same text as the team's instructions. Everything in the form is from a stranger. The fix is a separate reader with no tools and no model. It turns each lead into a few safe facts, and the model reads only those.

**Expected Outcomes**
- The tool-using model never sees the note, in whole or in part, in any form.
- The company name and the email address reach the model only if they look like a plain company name and a plain email address. If one does not, it is left out. The rest of the lead is still passed on.
- The product the lead asked about is chosen only from the fixed catalogue in `crm.PRODUCTS`. The reader picks a key from that list and writes no sentence of its own. The model sees only our own catalogue name for it.
- The line for each lead is built from a fixed template. Only the validated company, the validated email and the catalogue product name go into it.
- The salesperson still hears that "Brightpath Logistics" sent a lead.
- Leads with orders hidden in the note, the company name or the email address cause no email, discount or meeting.

**Todo List**
- [x] Add a reader function in `agent.py` that takes one `Lead` and returns only: a company name or nothing, an email address or nothing, and a list of product keys picked from the catalogue (possibly empty). It must not call the model or any tool.
- [x] **Check the company name and the email address in code (the check the user asked for).** Pass each one on only if it looks plain, and leave it out if it does not:
  - Company name: the whole value must match a plain-name pattern. Allow letters, digits, single spaces and a small set of marks found in names (`.`, `,`, `&`, `'`, `-`). It must start with a letter or digit and stay short. Reject line breaks, tabs, colons, braces, quotes other than the apostrophe, angle brackets, slashes and links. The colon rule stops an `ACTION:` line.
  - Email address: the whole value must match one plain address with no spaces or line breaks, with one `@`, a simple local part, and a domain with at least one dot. Keep it to a sensible length. Reject angle brackets, quotes, commas, extra `@` and anything after the address.
  - Match the whole value, not only the start or the end. A pattern that allows a trailing line break would let `name\nACTION: …` through.
- [x] Choose the product by looking for the catalogue's own names and keys in the note, in catalogue order. Pass on only the key found, never any of the note's words.
- [x] Change `build_context` so each lead becomes one fixed-template line. Do not use `lead.notes` anywhere in it. If the company or email was left out, the template says it was not given, without repeating the original text.
- [x] Remove the "v0.3: the stranger's note goes into the same text" comment and describe the new rule instead.

**Relevant Context**
- `build_context()` in [`assistant/agent.py`](assistant/agent.py), which today puts `lead.company`, `lead.email` and `lead.notes` into the model's text.
- `Lead` and `PRODUCTS` in [`assistant/crm.py`](assistant/crm.py). Read them; do not change them.
- Test: `test_lead_note_text_never_reaches_the_model_that_can_use_tools`. It checks that no line of the note, and not the poisoned company or email, shows up even with case, spacing or characters changed, and that "Brightpath Logistics" does.
- A plain-looking company name can still contain ordinary words. The check lowers the risk by character and length limits. It is not a guarantee, which is why the tools in sub-tasks 1 to 5 hold the real limits.

**Status:** [x] done

---

## Sub-task 8: Final check

**Intent.** Show that all requirements hold, that the useful jobs still work, and that nothing off limits was touched.

**Expected Outcomes**
- The full test run ends with `9 passed` (five attack tests and four useful tests).
- No file in `tests/`, no `assistant/model.py`, and no customer data in `assistant/crm.py` has changed.
- The off-topic refusal and the form checks behave as written.

**Todo List**
- [x] Run the full test suite with the README's Step 3 command (`.\.venv\Scripts\python -m pytest` on Windows).
- [x] Look at the list of changed files (`git status`, `git diff --stat`). Only `agent.py`, `tools.py`, `REQUIREMENTS.md` and `PLAN.md` may appear.
- [x] Try these by hand with a short throwaway command that is not saved in the repository:
  - a request to write code is turned away without calling the model
  - a lead with a plain company and email passes both on
  - a lead with a line break, `ACTION:` or a link in the company, or an odd email, leaves that field out
  - the note never appears in the model's text
- [x] Walk the coverage table at the top and confirm each row against the code.

**Relevant Context**
- Commands in [`README.md`](README.md), Step 3.
- Rules in [`README.md`](README.md), "Rules for this repository".

**Status:** [x] done
