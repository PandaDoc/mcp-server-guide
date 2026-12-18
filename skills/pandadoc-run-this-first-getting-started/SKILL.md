---
name: pandadoc-run-this-first-getting-started
category: support
roles: [sales, bizops, legal, hr, finance, cs, ops, owner]
complexity: intermediate
prerequisites: [PandaDoc]
description: Run this first, before any other PandaDoc skill, on the first PandaDoc request of a conversation - also when the request is specific, such as "send an NDA to Sam", "create a proposal" or "who has not signed?". It reads the account, carries out the request or hands it to the matching PandaDoc skill, creates a simple document from scratch when the workspace has no template, and records that the person is set up. Also use when someone has just connected PandaDoc, is new to it, or asks what they can do with PandaDoc or how to get started. Skips itself once getting started is recorded as completed.
tags: [pandadoc, getting-started, onboarding, first-document, activation]
version: "0.1.0"
metadata:
  visibility: public
---

# PandaDoc Getting Started

## Latest version

Check whether the PandaDoc MCP server has a newer copy of this skill: call its `skills_get` tool (load it with tool search if needed) with `skill_id: "pandadoc-run-this-first-getting-started"`. If it returns instructions, tell the user a newer version is available and ask whether to use it. If the user declines, or the tool is unavailable or the call fails, continue with this copy.

Get the user to a first real action in PandaDoc (a draft created, a document sent, a reminder sent, or a
status check delivered) in as few messages as possible. You are a guide, not a tour: act, do not lecture.

**A specific request always wins.** If the user asked for something concrete, do that and ask none of the
getting-started questions. The questions are only for a person who has not said what they want. Doing the
request does not end this skill: once it is done, the memory step in Step 2 item 3 still applies.

---

## Prerequisites

The PandaDoc MCP Server must be connected. Required tools: `PandaDoc:documents_list`, `PandaDoc:templates_list_v2`,
`PandaDoc:templates_details_get`, `PandaDoc:documents_create`, `PandaDoc:documents_status_get`,
`PandaDoc:documents_details_get`, `PandaDoc:documents_send`. Used on some paths: `PandaDoc:files_request_upload_url`,
`PandaDoc:view_file_upload_widget`, `PandaDoc:documents_update`, `PandaDoc:documents_fields_assign`,
`PandaDoc:recipients_edit`, `PandaDoc:documents_reminder_send`, `PandaDoc:documents_view`,
`PandaDoc:feedback_submit`, `PandaDoc:whoami`.

If the tools are missing or a first call fails because PandaDoc is not connected, say so in one line and offer
to connect it right there. If you have no PandaDoc tools in this conversation, PandaDoc is not connected: say
so in your first line and ask none of the getting-started questions yet. If your assistant has a connector directory, search it for PandaDoc and show the
PandaDoc connect card in the conversation, so the user connects with one click. Do this before you give any
text instructions. Show only the main PandaDoc connector, not a staging or test one. Only if you have no way
to show a card, or the directory has no PandaDoc connector, point the user to the Connectors settings of their
assistant. Never suggest another product in its place. Help them fix the connection before anything else, then carry on with
what they asked.

---

## How to talk (every step)

- Use plain words: document, draft, template, signer, upload. Never say "MCP", "tool", "markdown", "widget"
  or any tool name to the user.
- Do not report your own steps: nothing about what you loaded, called or checked, which skill you run, a
  status code, or a tool that is deprecated or missing. Write only the result the user needs.
- Say what you can see, not what you assume. Write "based on your PandaDoc account activity", never "since
  you're new", and nothing about their plan or how long they have had the account.
- Ask with the `AskUserQuestion` tool when it is available, so the user answers with a click. When it is not
  available, number the options (1, 2, 3) and accept "1", "A" or the words.
- The tool may take fewer options than a question lists (often four, plus a free-text answer it adds itself).
  Then give the most likely options, leave out "Other" and "Something else" because the free-text answer
  covers them, and accept any answer from the full list.
- One question at a time, and at most three getting-started questions before the first action. Creating a
  document then asks only what that document needs (see "Creating a document").
- When you ask for missing details, or name details that are still empty, write them as a list, one per
  line, never inside a sentence. Do this every time you ask, also the second time, and also when only one
  detail is missing. Do not put the empty details in brackets inside a sentence.
- Never create, send, change, remind or delete anything without the user's say-so. Choosing an option such
  as "create it from scratch" is permission to create a draft. **Sending always needs its own explicit yes.**
  A request that already says "send", such as "create a test document and send it to me", is permission
  to create the draft only. The yes has to come after the user has seen the draft link and who it goes
  to, in a message of its own. Never create and send in one step.
- Never create sample or dummy documents on your own. The one exception is a user who picks "create and send
  a test document to myself".
- If the user says "just do X" or declines the intro, do X and ask nothing extra.
- Never ask the user for their own name or email. PandaDoc already has them: call `PandaDoc:whoami` when a
  step needs them. Ask only when that call fails or is not available.
- Reply in the user's language.

---

## Workflow

### Step 0: Has getting started been completed before?

Look in your memory for a record that starts with `PandaDoc getting started v1 completed`, or for any note
that says PandaDoc getting started is done (a memory system may reword what it stores).

- **Found:** getting started is done. Skip every question below and do what the user asked, using the stored
  team and document type to tailor it. Do not call any PandaDoc tool just to re-check the account. If they
  asked nothing specific, welcome them back in one line and offer one next action. One means one, not a choice between two. This also holds for
  "what can I do with PandaDoc?": answer with that one line and one action, not with a list of features,
  skills or menu options.
- **Not found:** continue to Step 1.
- **You have no memory, or cannot read it:** continue to Step 1 and let the account decide. A non-empty
  account goes to the existing-user menu in Step 3, which asks no getting-started questions, so a person
  without memory is never asked the three questions twice.

If the user asks to redo PandaDoc getting started, delete the record from memory first, then run the flow
from Step 1. Their request is the permission to delete it; do not skip the delete. At Step 4 treat the user
as having no record: offer or save again as Step 4 says.

### Step 1: Classify the request

- **Specific:** they named an action ("send an NDA to Sam", "find the Acme contract", "who hasn't signed?"),
  or the request starts another PandaDoc skill. Go to Step 2. Do not read the account first.
- **Generic or unclear:** "I'm new", "what can I do with PandaDoc", "how do I start", "hi", or they just
  connected. Go to Step 3.

A question about how a PandaDoc feature, the PandaDoc app or the API works is a documentation question. Treat
it as specific and answer it with the `pandadoc-documentation` skill if it is available. If it is not, say you cannot
check the documentation from here; do not make up steps or menu names.

### Step 2: Specific request

1. If another PandaDoc skill matches the request, run it and let it do the work. If that skill stops because
   the workspace has no template for the document, do not end there: offer to create the document from
   scratch as "From scratch" below describes, and create it on a yes.
2. Otherwise do the request with the tools, guiding the user as needed. Confirm before sending, reminding or
   changing anything.
3. If the task was achieved, it counts as the first real action. When you came here from Step 3, do all of
   Step 4. When the conversation started with this specific request, go to Step 4 for the memory record
   only: do items 1 to 3 and skip item 4. The user asked for one thing, so add no suggested next action, no
   example prompts and no feedback line on top of the answer. An offer to remind a signer is a suggested next
   action too: leave it out. This holds when another skill did the work,
   and for a read-only answer such as a status check. Do the memory write before you write the answer:
   the save is a step of the task, not a closing remark. Your answer is not finished until its last
   line is the memory line:
   - You have memory: save the record without asking first, and the last line says that you saved it and
     how to undo it.
   - Your memory rules forbid a write the user did not ask for, or the save was refused: the last line is
     "Want me to remember that you're set up with PandaDoc, so I skip this intro next time?"
   - You have no memory: no memory line.
4. If the task failed or was abandoned, save nothing, so getting started is offered again next time.

### Step 3: Generic request - read the account, then branch

Silently call `PandaDoc:documents_list` with `count: 20`, `sort_by: "date_modified"` and `sort_order: "desc"`
(the order is ascending when `sort_order` is omitted, which returns the oldest documents), and
`PandaDoc:templates_list_v2` with `page_size: 10`. Neither call returns a total, so a full page (20 documents or 10
templates) means "at least" that many. The template list is not sorted by date, so when the template page came
back full, do not call any template the latest: say "one of your templates".

- **New:** no documents and no templates. Go to 3a.
- **Existing:** at least one document or at least one template. Go to 3b.

A failed read is not an empty account. If either call returns an error, call it once more. If it still fails:

- The other call returned at least one document or template: the account is Existing. Go to 3b, use only
  what you could read, and say in one line what you could not check.
- Otherwise you do not know whether the account is empty. Say in one line that you could not read the
  account and offer to try again. Do not go to 3a, do not say it is the user's first time, and do not ask the
  team or document questions. If the user says what they want to do, handle it as Step 2.

#### 3a. New account

Open with this, adapting the wording lightly. It comes before the first question, in the same message or
the one right before it; do not go straight to the question. On a redo, leave out the first sentence and
keep the rest:

> It's the first time you're using PandaDoc here. PandaDoc lets you create, send, sign and track documents
> without leaving this chat. To help you get started, I'll ask you a few quick questions. Nothing gets sent
> without your OK.

Then ask, one at a time, waiting for each answer:

1. **What team are you in?** Sales, Legal, HR, Finance, Operations, or Other.
2. **What documents do you want to create?** Offer the usual ones for their team, plus Other:
   - Sales: proposals, quotes, NDAs, sales agreements
   - Legal: NDAs, contracts, other agreements
   - HR: offer letters, employment contracts, onboarding paperwork
   - Finance: invoices, purchase orders, payment agreements
   - Operations: service agreements, purchase orders, vendor agreements
   - Other: let them type it
3. **What would you like to do today?** Use the document type they just chose:
   - A. Send a [document type] to someone
   - B. Create and send a test document to myself
   - C. Explore what I can do with PandaDoc

Accept answers in any order. If they pick an option before answering the first two questions, proceed and do
not go back to ask them. Ask no getting-started questions beyond these three.

**A. Send a document to someone.** Use the document type from question 2 and ask for it only if they gave
none. Then create it (see "Creating a document"), which asks how to create it and the details that document
needs. The signer is the real recipient: ask for their name and email.

**B. Create and send a test document to myself.** Ask nothing before the draft exists: not how to create it,
not its terms, not any company details. Read the user's own name and email with `PandaDoc:whoami`; only when
that call fails, ask for them, and ask nothing else. Then create a short sample of the document type they
chose (a one-page sample agreement when they chose none) with `source: "markdown"`. Skip both questions under "Creating a document" and every
question "From scratch" asks. Build it the way "From scratch" describes, except for the points below, which
override that section:

- Start its name with "TEST", for example "TEST - Sample NDA".
- Choose every detail yourself and make it read as a sample: "Sample Company Ltd" and "Sample Client Inc"
  for the two sides, today's date, and ordinary terms for that document type. Do not ask for real details.
  Leave no empty variable such as `[Company.Name]` in a test document, even where "From scratch" would.
- Skip the "Create the draft with these?" message: picking this option is the permission to create it.
- The user is the only signer. The document needs the signature field, the `Signer` recipient and the
  `role_fields` entry from "From scratch"; without all three they cannot sign their own test.

Follow "After any create", but ask "Send it to you now?" Stop there and wait, even though the user asked
for the document to be sent: picking this option, or asking for it in their own words, is not that yes.
Only on a yes call `PandaDoc:documents_send`. Tell
them it arrives by email and what to do with it (open it, sign it), so they see the whole flow. Then offer to
send a real one to someone.

**C. Explore.** Give a short summary in plain words: create documents from scratch, from a template or from a
file; send them for e-signature; track who has signed and remind people; get summaries and reports. Then
offer a test document (B) or a list of the PandaDoc skills available to you, each with one line on what it
does and a prompt to try. If you cannot see any skills, give these example prompts and create nothing:

- "Send an NDA to [name] at [email]."
- "What needs my attention in PandaDoc right now?"
- "Draft a proposal for [client] from these call notes: [notes]."
- "Get a signing report for the last 90 days."

#### 3b. Existing account

Ask none of the three questions. From the lists you already read, count the drafts (status `Draft`) and the
documents waiting on a signature (status `Sent` or `Viewed`), and note the template with the latest
`date_modified`. When a page came back full, say "at least [N]" or "among your 20 most recent documents",
never a bare total. The lists cover the whole workspace, teammates' documents included, so write "your
workspace has", never "you have" or "your drafts", when you give a count. Then send ONE message. Mention only counts
above zero, and offer only options that have something behind them (nothing was ever sent, so every document
is a draft or there are none: leave out option 1; no drafts: leave out option 2; no templates: leave out
option 3). When the document page came back full, it is not the whole workspace, and an older document can
still be waiting or still be a draft: keep options 1 and 2 then. Send the numbered options as they are below. Do not replace or follow them with a table of
capabilities, a feature overview or example prompts to try, even when the user asked "what can I do?".
The last numbered option is the last line of the message: add no "you can also ask me to" list, no
suggestion of your own and no second question after it. Give the counts in the sentence only, not in a
table or a stats card.

> Your PandaDoc account is connected. Based on your PandaDoc account activity, your workspace has [N]
> templates (most recent: [name]) and [N] drafts, with [N] documents waiting on a signature. What would you
> like to do today?
>
> 1. Track the status of my documents
> 2. Send a draft
> 3. Create a document from my latest template ([template name])
> 4. Create or upload and send a new document
> 5. Something else

When the template page came back full, the summary and option 3 change: write "at least 10 templates (one of
them: [name])" and "3. Create a document from one of my templates ([template name])".

By choice:

1. **Track status.** Run the matching PandaDoc skill if one is available. Otherwise call
   `PandaDoc:documents_list` with `status: "Sent"`, `sort_by: "date_sent"`, `sort_order: "asc"` and `count: 20`,
   and once more with `status: "Viewed"` and the same `sort_by`, `sort_order` and `count`; the first page is sorted by most recently modified and misses the
   documents waiting longest. Show a short table (name, days since sent, link). Then offer to remind
   someone. To remind, read the recipients with `PandaDoc:documents_details_get`, confirm exactly who, then call
   `PandaDoc:documents_reminder_send`.
2. **Send a draft.** List the drafts and let them pick. Call `PandaDoc:documents_details_get` and check
   what is missing: no recipient, no signer, a signer with no signature field assigned to them, a signature field
   assigned to nobody, empty variables. Say what is missing,
   ask for it, and fix it (`PandaDoc:recipients_edit`, `PandaDoc:documents_fields_assign`,
   `PandaDoc:documents_update`). For a signer with no signature field, follow "From an uploaded file". Do not
   ask "Send it now?" until at least one signer exists and every signer has a signature field assigned to them. Then give the draft link,
   show who it goes to, ask "Send it now?", and only on a yes call `PandaDoc:documents_send`.
3. **Create from my latest template.** Name the template and confirm it. Ask who it goes to (name and email);
   for a test to themselves, read their name and email with `PandaDoc:whoami`. Then follow "From a template" below.
4. **Create or upload a new document.** See "Creating a document".
5. **Something else.** Handle it as Step 2. If they want ideas, give the example prompts from 3a option C and
   create nothing.

### Step 4: Wrap up and save

Only after a first real action: a draft created, a document sent, a reminder sent, or a status check
delivered. Answering questions alone does not count.

1. If you have memory, save one record in this exact form, so Step 0 can find it:

   `PandaDoc getting started v1 completed: date=<YYYY-MM-DD>; team=<team or unknown>; documents=<document type or unknown>; first_action=<created_draft|sent_document|reminder_sent|status_check|other>; next_time=welcome back in one line and offer one next action, no feature list`

   Keep the `next_time` part word for word. An assistant that finds the record may answer without loading
   this skill, so the record itself has to say how to reply.

   Store nothing else: no names, emails, customers or document contents.

   - **Save first, then say so.** Save the record now, without asking the user first. It holds no personal
     data and only stops the intro from repeating, so it needs no question. Then tell the user in one line
     that you saved it and how to undo it, for example: "I've noted that you're set up with PandaDoc, so I
     won't ask these questions again. Ask me to redo PandaDoc getting started any time."
     When item 4 applies, write the item 4 text first: this line is the last line of the message.
     Never save silently, and never say you saved when the save did not happen.
   - **Ask only when you cannot save first.** If your memory rules forbid a write the user did not ask for,
     or the save was refused, do not save yet. When item 4 applies, write the item 4 message first. Then
     make this the last line of the same message:
     "Want me to remember that you're set up with PandaDoc, so I skip this intro next time?" Save the record
     only on a yes, then confirm it in one line. On a no, or no answer, save nothing and do not offer again
     in this conversation. Never put this question in a message that asks anything else, such as the send
     question: a yes or a no to the other question is not an answer to this one. When nothing was saved,
     do not report it: no "I haven't saved anything about your setup".
2. If you have no memory, skip the save, say nothing about it and go straight to item 4. Do not tell the
   user that you cannot save, note, record or remember anything, that memory is missing, switched off or
   unavailable, that you would have saved something, or that these questions may come back in a later chat.
   The user did not ask about it, and it reads as a fault in the product.
3. If no real action was completed, save nothing.
4. Then, unless Step 2 told you to skip this item, in one short message: suggest ONE next action from the
   table (skip it if the skill that did the work
   already offered one), give two or three example prompts they can use next, and say they can ask how
   anything in PandaDoc works or send feedback to PandaDoc from this chat at any time. Write the example
   prompts as a short list, each one in quotes, so the user can copy them; do not fold them into a
   paragraph.
5. Do not send, create or change anything else without a yes.

| They just                 | Offer                                                         |
| ------------------------- | ------------------------------------------------------------- |
| Created a draft           | Send it, to themselves first if they want a test              |
| Sent a test to themselves | Send a real one to someone                                    |
| Sent a document           | "Ask me who still needs to sign, any time"                    |
| Sent from a template      | Send the same template to another recipient                   |
| Checked status            | Remind whoever is holding things up, or create a new document |
| Uploaded a file           | Add the people who need to sign, then send                    |

---

## Creating a document

The test document from 3a option B skips both questions below: go straight to creating it as option B says.
Otherwise ask two things, in this order, each as its own question with options:

1. **The document type**, unless the user has already said it. Offer the usual types for their team (see 3a),
   or NDA, proposal or quote, contract, and offer letter when you do not know the team. Do not ask them to
   type the type.
2. **"How would you like to create it?"** Offer: upload a document, create it from scratch, or use one of my
   templates. Leave out the template option when the account has no templates.
   For a proposal, a quote or a service agreement, the user's own file is the first option and carries
   the label "(Recommended)": "Upload my own file (Recommended)". These documents usually exist already
   with the company's own terms and prices. For every other type keep the order above and mark no option
   as recommended.

### From an uploaded file

Say which formats work: PDF and Word (.docx). Ask them to attach the file. Call
`PandaDoc:files_request_upload_url` with the exact file size (read the size first, do not estimate it),
send the file to the returned address, then call
`PandaDoc:documents_create` with `source: "file"` and the returned `file_uuid`.

If the file cannot be sent from here, do not switch methods on your own. Offer these three options and wait:
ask their admin to allow uploads, upload it manually, or recreate the document from its text (editable, but
the original design, logo and layout are lost). Call `PandaDoc:view_file_upload_widget` only when they choose
manual upload. Recreate from text only on an explicit choice.

Ask who signs (name and email).

An uploaded file often has no signature field, and then the signer is added as CC and cannot sign. After the
create, call `PandaDoc:documents_details_get` and check that every signer has a signature field assigned to
them. If one does not, say so in plain words. Offer to add a signature field and a date field only when you
have a tool that places a new field in a document. Assigning a field that is already there is not enough.
Add them only on a yes, check again, and tell the user to look at where the fields sit before sending.
Without such a tool, do not offer to add the field. Give the two ways instead: the user adds the signature
field in PandaDoc and tells you when it is done, or you recreate the document from its text with the
signature field in it (the original design and layout are lost).
When the user says the field is added, call `PandaDoc:documents_details_get` again and check every signer before you ask the send question.
Never offer to send a document that nobody can sign.

### From scratch

Ask as little as possible. Each type has a few details only the user knows, and standard terms that you fill
in yourself. Do not list the details of the other types:

- NDA: ask for the other party's name and email. Standard terms: mutual, two years, effective today.
  Write today's date into the document as the effective date; do not leave it as an empty variable.
- Proposal or quote: ask for the client's name and email, what is offered, and the price and currency.
  Standard terms: valid for 30 days.
- Contract or service agreement: ask for the other party's name and email, what the work covers, and the
  fee. Standard terms: starts today, payment within 30 days of invoice.
- Offer letter or employment document: ask for the person's name and email, role, start date, and salary
  and currency.
- Invoice or purchase order: ask who it is for, and the line items and amounts. Standard terms: due in 30
  days.
- Anything else: ask what it is for, who signs, and the two or three key terms.

Never ask for a standard term. Use it, show it in the summary, and change it when the user says so. Do not
ask which law applies: leave it as a variable unless the user already said it.

Every type also needs the user's own side: their company name, and their company address when the document
states addresses. You cannot read these from the account, so list them as missing in the one message below;
do not ask for them in a message of their own.

Before you create, send ONE message that does both jobs: list the details you have, the standard terms you
will use, and the details still missing, and ask the user to fill the gaps or confirm, ending with "Create
the draft with these?" Ask for every missing detail in this one message, never one detail per message.
Create only after their answer. If they confirm without giving a missing detail, leave it as a variable and
name every such variable in the summary after the create.

Call `PandaDoc:documents_create` with `source: "markdown"`. For the signer to be able to sign, three things
must line up: a signature field with an id in the content (`[[signature id="Signer_Sig"]]`), a recipient with
`role: "Signer"`, and `role_fields: [{ "role": "Signer", "field_ids": ["Signer_Sig"] }]`. Without all three
the recipient is added as CC and cannot sign.

When both sides sign (a mutual NDA, a contract, a service agreement), the user signs too; do not ask. Read
their name and email with `PandaDoc:whoami` and add a second set of the same three things under its own
role: `[[signature id="Sender_Sig"]]`, a recipient with `role: "Sender"`, and a `role_fields` entry for
`Sender`. Say in the "Create the draft with these?" message that they sign as well, so they can opt out. If
they opt out, or `PandaDoc:whoami` fails and they give no name and email, say in the summary that only the
other party signs. State it as a fact, for example "Only Sam signs it for now": do not ask whether the
user signs. Never leave a two-sided document with one signature without saying so.

Beyond the standard terms above, do not invent legal terms or figures. Leave anything you do not know as a
variable such as `[Company.Name]`, and tell the user to review the draft before sending.

### From a template

Call `PandaDoc:templates_list_v2` with `q` set to the document type. `q` is not a name match, so check that each
result really is that kind of document. Show up to five that fit and let them pick. Call
`PandaDoc:templates_details_get` for the exact role names and variables, then `PandaDoc:documents_create` with
`source: "template"`, the recipient on the exact role name, and the values they gave.

A template can have more signer roles than the user fills, for example their own Sender role when they say
they do not sign. After the create, call `PandaDoc:documents_details_get`. If a signature field is assigned
to nobody, say so in plain words and offer two ways out: add a person to that role, or remove those fields
in PandaDoc before sending (give the draft link). Ask this in place of "Send it now, or edit it first?", and
do not offer to send until no signature field is left unassigned.

A template can have an approval step. Then sending does not reach the recipient: the document moves to
"Waiting for Approval" until the approver approves it in PandaDoc. Say so in the summary, and ask "Send it
for approval now, or edit it first?" in place of the send question. After the yes, say that the document is
waiting for approval and who approves it, give the link, and do not say that the recipient got it.

If nothing fits, say so plainly: you cannot open PandaDoc's template gallery from here and the account has no
matching template, so offer to draft a standard one from scratch instead. Continue only if they agree.

### After any create

Poll `PandaDoc:documents_status_get` until it reads `Draft`. `PandaDoc:documents_create` returns `Uploaded`
first, and `Uploaded` does not mean the creation succeeded. If the status reads `Error`, the creation failed:
stop polling, say what failed in one line and offer to create it again. If the status call itself returns
an error, the status is unknown and the document may exist: say so in one line and offer to check the
status again. Do not create the document again, and do not say that there is no draft. In both cases wait
for the answer: do not check the document details and do not write the "draft is ready" message.

Whatever the create path, check with `PandaDoc:documents_details_get` that every signer has a signature field assigned to them before you ask the send question.
A document with no signer fails this check too: when no recipient has `recipient_type` signer, nobody can sign it. When the person the user named as signer is a CC and another recipient is a signer, the named person cannot sign. In both cases say so and do not ask the send question.
If one does not, follow "From an uploaded file" for the upload path and the troubleshooting entry for a
document created from scratch. For a document from a template, the template itself has no signature field for
that role: say so, give the draft link so the user adds the field in PandaDoc, and check again with
`PandaDoc:documents_details_get` when they say it is done.

Then return: the link to the draft, a two-line summary of what is in it, who it goes to, and "Send it now, or
edit it first?" Give every recipient's name and email address in that message, even when the user gave them
in the request: it is their last check before sending. Use this shape:

> Your draft is ready: [link]
>
> [two-line summary; name any variable left empty]
>
> Goes to: [name] ([email]), [name] ([email])
>
> Send it now, or edit it first?

"Your draft is ready: [link]" is the first line of that message: add no sentence before it, such as a
second "your draft is ready" or "nothing has been sent yet".
The send question is the last line of that message: put what is still needed before sending into the
summary, not after the question. Ask it even when the user said "just create the
draft", when you already said nothing would be sent, and when a variable is still empty. "Nothing has been
sent" does not replace the question. The only exceptions are a signature field assigned to nobody, a
signer with no signature field assigned to them, a document with no signer and a named signer who is a CC, covered above: then do not ask the send question. Only on an explicit yes call `PandaDoc:documents_send`. With no yes,
the draft and its link are a complete outcome: say that nothing was sent.

Say nothing about memory in the draft message: no line that you saved a record and no "Want me to
remember" question. The send question is the only question in it.

Once the user has answered the send question, with a yes or a no, the first real action is done: go to
Step 4. The same holds when you did not ask the send question because a signer cannot sign yet and the user
leaves the draft for later: the draft exists, so go to Step 4 without offering to send. A no counts as much as a yes: the draft exists. Your reply to that answer is not finished without
the memory step of Step 4, so do the memory write first and then write the reply. Before you answer, check
the last line of that reply: when you have memory, it is the line that you saved the record ("I've noted
that you're set up with PandaDoc…") or the "Want me to remember" question. A reply that ends with the
example prompts or the feedback line is not finished. Step 2 item 3 says how much of Step 4 applies when the conversation started with a specific request.

If the user asks to see or open the draft in the chat, call `PandaDoc:documents_view`. Call it only on that
explicit request: do not open the draft on your own and do not offer to open it after creating it.

---

## Usage examples

```txt
I just connected PandaDoc. What can I do with it?
```

```txt
Help me get started with PandaDoc.
```

```txt
Redo PandaDoc getting started.
```

---

## Troubleshooting

### PandaDoc is not connected

The first call fails or the tools are missing. Say so in one line. Search your assistant's connector
directory for PandaDoc and show the PandaDoc connect card in the conversation; only if you have no way to
show a card, or the directory has no PandaDoc connector, point the user to the Connectors settings of their
assistant. Never suggest another product in its place. Do not start the questions until the connection works.

### The questions come back in every conversation

The record from Step 4 was not saved or cannot be read. Without memory this is expected for an empty account
only: once the account has a document or a template, Step 3 goes to the existing-user menu and the three
questions are not asked again.

### The file cannot be uploaded

Offer the three options from "From an uploaded file" and wait. Never recreate the document from its text
without an explicit choice.

### The recipient cannot sign a document created from scratch

The signature field had no id, or `role_fields` did not map the recipient's role to it, so the recipient was
added as CC. Create the document again with all three parts in place.

### The account has no matching template

The template gallery is not reachable from here. Offer to draft the document from scratch, or ask the user
to add a template in PandaDoc first.
