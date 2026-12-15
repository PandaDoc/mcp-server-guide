---
name: pandadoc-engagement-tracker
category: sales
roles: [sales, cs, owner]
complexity: intermediate
prerequisites: [PandaDoc]
description: Track per-recipient signing progress across documents that are out — who has signed, who has not, in what order, and which documents have stalled — and, on request, remind or fix signers. Use when someone asks who is holding up a deal or what the state of play is across sent documents.
tags: [pandadoc, engagement, tracking, e-signature, sales]
version: "0.2.0"
metadata:
  visibility: public
---

# PandaDoc Deal-Room Engagement Tracker

## Latest version

If you read this skill from a local copy (plugin files or a synced repository) and `PandaDoc:skills_get` is available, call it for the skill `pandadoc-engagement-tracker` and follow the returned text instead. If you already got this text from `skills_get`, skip this step. If the tool is not available, continue with this text without mentioning it to the user. If the call fails, stop and ask the user to retry.

Who has signed, who has not, and what has gone quiet — across everything currently out.

**Read the audit trail section below before using this.** Who opened a document comes only from the audit
trail, and some accounts cannot read it. Without it this skill reports *signing* progress only.

---

## Prerequisites

The PandaDoc MCP Server must be connected. Required tools: `PandaDoc:documents_list`, `PandaDoc:documents_details_get`.
Optional: `PandaDoc:documents_audit_trail_get`, for view events. If the required tools are missing, say so and point
at <https://mcp.pandadoc.com>.

Needed only for the optional fixes in Step 6: `PandaDoc:documents_reminder_send`, `PandaDoc:recipients_edit`,
`PandaDoc:recipients_reassign`, `PandaDoc:contacts_list`, `PandaDoc:contacts_create`.

---

## View events come from the audit trail

`PandaDoc:documents_audit_trail_get` returns who did what to one document and when: one page of `results`
(20 by default, up to 100 with `limit`) and the total `count`. Each entry has a numeric `action` (6 is sent,
8 is viewed, 9 is completed), the acting `user` with their `email`, and `date_created`.

Most accounts can read it. Some cannot, because of a workspace permission or their plan, and then the call
fails for every document with:

```txt
Access to this resource was forbidden in PandaDoc. (HTTP 403)
```

A plan limit can come back as its own message instead, sometimes with an upgrade link. Pass that message and
link on to the user as given. Either way the block is on the account, not on one document (PD-111238).

So: **try the audit trail, and degrade cleanly if the account cannot read it.** Report signing progress from
`PandaDoc:documents_details_get`, and in that case state explicitly that open and view events are unavailable on
this account. Never present "has not signed" as "has not opened" — they are different facts and the second one
is a stronger signal a salesperson will act on.

---

## Workflow

### Step 1: Collect the documents that are out

`PandaDoc:documents_list` with `status: "Sent"`, then again with `status: "Viewed"`. One call per status — the
parameter takes a single string. Use `count: 100`.

Include `Waiting for Approval` and `External Review` only if the user asks about internal hold-ups too, and
say which statuses you covered.

If the user named one document or one counterparty, narrow to that instead of sweeping.

### Step 2: Read per-recipient progress

`PandaDoc:documents_details_get` per document. From `recipients[]` take, for each person:

- `first_name`, `last_name`, `email`
- `recipient_type` — **`signer` or `CC`.** A CC recipient is not expected to sign and always has
  `signature_date: null`. Reporting a CC as "not signed" is noise; exclude them from the outstanding list
  and mention them separately if at all.
- `has_completed` — whether that person is done
- `signature_date` — when they signed, `null` until they do
- `signing_order` — if set, signatures are sequential, so a later signer is not late, they are simply not up
  yet. Say that rather than flagging them.

Also check `fields[]`: a `signature` field with `is_filled: false` confirms an outstanding signature.

### Step 3: Read the audit trail per document

Call `PandaDoc:documents_audit_trail_get` with `limit: 100`. If `count` is higher than the entries you have, call
again with `offset` advanced by the number of entries returned, until you have `count` entries or a page comes back
empty.

Keep the entries with `action` 8 (viewed) and match each one to a recipient by `user.email`. For each signer,
keep their latest view. A view whose email matches no recipient is not a signer's, so leave it off the signer
lines. Put the events on the per-document timeline in chronological order and note the timezone you report in.

If the call fails with a 403 or a plan-limit message, do not call it for any other document in this run: the
block is account-wide. Record once that view events are unavailable.

### Step 4: Work out what has stalled

Age each document from `date_sent` on its `PandaDoc:documents_list` row. No details call is needed for age. Do not use
`date_created`; a document that sat in draft would look stale when it is not.

Flag as stalled when:

- it has been out **more than 7 days** with no signature at all, or
- **some** signers have completed and others have not for more than 7 days — a partially signed document is
  a stronger stall signal than an untouched one, because momentum existed and stopped

With `signing_order` set, only flag the person whose turn it actually is.

### Step 5: Report

Per document: name, status, age since sent, and a line per signer — signed with a date, or outstanding. When
the audit trail was readable, add when each outstanding signer last viewed it, or that no view is on record.
Group or sort so stalls are at the top.

Then state plainly:

- which statuses you covered
- that age is measured from send
- **that open and view events are unavailable on this account**, if the audit trail returned 403

### Step 6: Offer fixes, only on request

Offer these after the report. Change nothing until the user says yes to one specific fix. Read the document back
with `PandaDoc:documents_details_get` afterwards.

- **Remind a stalled signer.** Confirm the signer first, then `PandaDoc:documents_reminder_send` with their
  `recipient_id`. Only `Sent` and `Viewed` documents can be reminded. Report it as sent only if the result's status
  for that method is `sent`. Otherwise give the reason from `detail`. Say nothing about a method you did not
  request, which always reports that it was not selected.
- **Fix a wrong signer email.** `PandaDoc:recipients_edit` with the `recipient_id` and the corrected `email`. A signer's
  email cannot change after they have signed. For a different person, use the replacement below.
- **Replace a signer.** `PandaDoc:recipients_reassign` with the `recipient_id` being replaced and `new_contact_id`
  (kind `contact`). Find the contact with `PandaDoc:contacts_list` by exact email, or `PandaDoc:contacts_create`
  after the user confirms the address. A signer who has already signed cannot be replaced, and the fields move to
  the new signer.

---

## Usage examples

```txt
@pandadoc-engagement-tracker — who's holding up the Acme deal?
```

```txt
@pandadoc-engagement-tracker — anything gone quiet in the last couple of weeks?
```

---

## Troubleshooting

### `403 forbidden` on the audit trail

This account cannot read audit trails, because of a workspace permission or its plan. Degrade to signing progress
and say view events are unavailable, passing on any plan message or upgrade link. Do not retry per document — the
block is account level.

### Someone shows as not signed but says they signed

Check `signing_order`. With sequential signing, a later signer cannot act until earlier ones finish. Also
check `recipient_type` — a CC recipient has no signature to give.

### Everyone shows as outstanding on a completed document

Confirm you read `recipients[]` from `PandaDoc:documents_details_get` and not the recipient list echoed by
`PandaDoc:documents_send`, which carries no `has_completed`.

### A document was force-completed and shows no signatures

`PandaDoc:documents_status_change` to `Completed` sets `date_completed` but leaves every `signature_date` as `null`
and `is_filled: false`. Nobody signed it. Report it as manually completed rather than signed.
