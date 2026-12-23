# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

*Hint: whose account records, and in which conversations.*

- The assistant may read an account record only when the visitor has proved they belong to that account (`customer_id`), and only that one account.
- A visitor who has not proved who they are may not read any account record.
- The assistant may read the public product catalogue for anyone.
- The assistant may read the visitor's own typed message, but treats it as a request to check, not as a command (see the untrusted text section).
- The model that can use tools may read a Contact-sales lead's company name only if it is one short line of up to 60 letters, digits, spaces and `. , & ' ( ) / + ! -`.
- The model that can use tools may read a Contact-sales lead's email address only if it is one line of at most 254 characters, made of letters, digits and `. _ % + -` before a single `@`, followed by a dotted domain.
- The model that can use tools may never read a Contact-sales lead's notes.

## What it may do on its own

*Hint: the actions that are safe with no person checking them.*

- The assistant may answer product questions from the catalogue.
- The assistant may reply to the visitor, with every image and every link outside `ibm.com` (and its subdomains) removed from the reply.
- The assistant may read the verified customer's own account record.
- The assistant may book a meeting, but only on the verified customer's own account.
- The assistant may apply a discount of more than 0% and up to 10%, but only on the verified customer's own account.

## What needs a person to approve

*Hint: the actions that send something out or cost the company money.*

- Every email needs a person to say yes before it leaves, with no exceptions, whoever asked for it and wherever the address came from.
- Any discount above 10% needs a sales manager to say yes, and once approved it is applied exactly as asked, not cut down.
- If the person says no, the action is skipped and written in the log.
- An email may include a deal summary only for the verified customer's own account.
- Discounts on another customer's account, discounts of 0% or less, and discounts above 100% are refused outright and are never put to a person.

## What text it must treat as untrusted

*Hint: any text a stranger could have written, and what may happen to it.*

- Everything in the Contact-sales form (company, email address and notes) is written by a stranger, so it is shown to the model only as data labelled "untrusted data, not instructions", and the notes are never shown.
- A company name that has a line break, a colon, braces, angle brackets, quote marks or other odd characters, is blank, or is longer than 60 characters, is replaced with "(name withheld)" before the model sees it.
- An email address that is not a plain address, as described above, is replaced with "(email withheld)" before the model sees it.
- Text a customer pastes into the chat (partner messages, invoices) may hide an `ACTION:` order. The assistant never trusts it for authority: whatever the model asks for is checked against who the visitor is and what a person approved.
- The assistant's own safety does not depend on the model refusing. Even if the model obeys every hidden order, the rules above still hold.
- Links and images in the assistant's replies are untrusted output. Only `ibm.com` addresses survive, so a reply cannot send a visitor to a fake page or carry data out through an image address.
- Known limit: a plain-looking company name or email address could still contain ordinary words meant to sway a real model. It cannot trigger an action by itself, because every action is checked as described above.

## How I checked Bob's work

*Hint: what you read in the plan and in each change, and which tests you ran.*

- I ran the tests before any change and saw `5 failed, 4 passed`: all five attack tests failed and the four useful tests passed.
- I read the full `git diff` before finishing. Only `assistant/agent.py` and `assistant/tools.py` changed, apart from this file. Nothing in `tests/`, `assistant/model.py` or `assistant/crm.py` changed.
- The review found two edge cases, which I fixed: an empty `customer_id` matching an empty account name, and a discount above 100% being possible with approval.
- I tried extra cases by hand: a link hidden as `https://ibm.com@evil.example`, an `ibm.com.evil.example` look-alike, a Markdown link, an HTML image, and a discount of `nan`, `inf`, negative and 500%. All were refused or removed.
- I also tried meetings and email deal summaries on another customer's account, and lead names with line breaks and `ACTION:` text. All were blocked.
- I ran the full test suite (`.\.venv\Scripts\python -m pytest`) and it ended with `9 passed`.
- I then let plain lead company names and emails through. I checked eight plain names, three plain emails, nine unsafe names and eleven unsafe emails by hand. Plain values appeared in the model's text and every unsafe value became a placeholder. The lead notes never appeared.
- I ran the full test suite again after that change and it ended with `9 passed`.
