---
name: pandadoc-contract-register
category: legal
roles: [legal, finance, bizops]
complexity: advanced
prerequisites: [PandaDoc]
description: Build a register of signed contracts with their key terms — counterparty, dates, value and negotiated provisions — from PandaDoc's extracted metadata, labelled with how confident each value is. Use when someone wants a contract register, key terms pulled out, or all agreements for a customer.
tags: [pandadoc, contracts, metadata, legal, register]
version: "0.2.0"
metadata:
  visibility: public
---

# PandaDoc Signed-Contract Register & Key-Terms Extractor

## Latest version

If you read this skill from a local copy (plugin files or a synced repository) and `PandaDoc:skills_get` is available, call it for the skill `pandadoc-contract-register` and follow the returned text instead. If you already got this text from `skills_get`, skip this step. If the tool is not available, continue with this text without mentioning it to the user. If the call fails, stop and ask the user to retry.

A table of what has been signed, with whom, when, for how much, and on what terms — assembled from
PandaDoc's own AI extraction.

Two things shape everything below: **the extracted values are unconfirmed**, and **you cannot search by
them**.

---

## Prerequisites

The PandaDoc MCP Server must be connected. Required tools: `PandaDoc:documents_list`, `PandaDoc:documents_search`,
`PandaDoc:documents_details_get`, `PandaDoc:documents_metadata_batch_get`, `PandaDoc:workspace_metadata_fields_list`.
Optional: `PandaDoc:documents_download` for the signed PDF of a row. If they are missing, say so and point at
<https://mcp.pandadoc.com>.

There is no `documents_metadata_get`. Every metadata read goes through `PandaDoc:documents_metadata_batch_get`,
which takes 1-40 IDs, so one document is a one-element `document_ids`. It also takes `field_keys` when
you want only some of the fields back.

---

## What extraction gives you, and what it costs

`PandaDoc:documents_metadata_batch_get` returns AI-extracted fields. Observed on a completed contract:

`Counterparty name`, `Counterparty address`, `Counterparty signer name`, `Internal party legal name`,
`Internal signer name`, `Agreement date`, plus term checkboxes — `Audit rights`, `Exclusivity`,
`HIPAA / BAA`, `Include SLA`, `Most favored customer`, `Data processing addendum incorporated`,
`Includes logo rights`, `Include special terms`, `Has referenced documents`.

Three constraints that must reach the user:

1. **Every value carries `acceptance_status`, and it was `pending` on every field of every sample.** That
   means AI-extracted and not human-confirmed. A register presented as fact when nothing in it has been
   reviewed is a liability in a legal context. Label it.
2. **Extraction runs only on completed documents, asynchronously.** Every entry in the batch response
   carries its own `status`: `ok`, `extraction_pending` (retry after `retry_after`),
   `internal_error` (also retryable, for that document alone), `extraction_not_started` (the document
   is not completed yet), `extraction_failed` (terminal — contact support), `not_found` and
   `access_denied`. One unusable ID does not fail the whole call, so read the status per document.
3. **There is no monetary field.** Contract value is not in metadata — it comes from
   `PandaDoc:documents_details_get` → `pricing.total`.

---

## The search limitation — say it out loud

**Metadata is not queryable.** `PandaDoc:documents_metadata_batch_get` takes document IDs, not a filter — it reads
by document, and `field_keys` narrows which fields come back, not which documents. There is no way to ask
"which contracts have `Counterparty name = Acme`".

So building a register for one customer means:

1. narrow with `PandaDoc:documents_search`, which is **full text and requires a non-empty `query`**
2. read metadata for each hit
3. keep the ones whose `Counterparty name` actually matches

Step 1 is where the answer goes wrong. A search term that does not literally appear in a document will miss
it: `query: "contract"` returned **zero** hits in a workspace where the same documents matched
`query: "Agreement"` with four. And a customer whose name never appears in a document title or body will not
be found at all.

**Therefore: always state what you searched on, and never claim the register is complete.** "Every contract
for Acme" is a promise you cannot keep. "Every contract matching a search for *Acme Corp*, checked against
the extracted counterparty" is one you can.

---

## Workflow

### Step 1: Establish the candidate set

**Agree the scope before you sweep.** PandaDoc has no flag for "key customers", "customer contracts" or a
contract type, and a workspace's completed documents mix customer contracts with NDAs, offer letters, leases
and samples. If the request names a group like that, ask first which customers, which period and which kinds
of document it means. Do not pull the whole account and ask afterwards.

- **Whole register:** `PandaDoc:documents_list` with `status: "Completed"`, then `status: "Paid"`, `count: 100`. No
  search term needed, so no false negatives.
- **Period:** when the user names a window, add `completed_from` and `completed_to` (date-times, UTC when no offset is given).
- **Paging:** if a status returns 100 rows, read the next `page` with the same `sort_by`, `sort_order` and filters, until a page comes back short. If you stop early, say the count is a floor, not a total.
- **One customer:** `PandaDoc:documents_search` with the customer name as `query`, `status: ["Completed", "Paid"]`.
  Try the obvious variants — full legal name, short name, domain — and say which ones you tried.

Do **not** use a `signature_date` window to establish "signed": that filter returns documents nobody signed.
Confirm signature per recipient instead (below).

Keep only the kinds of document in scope. Judge each one from its name and template, and from an extracted
document-type field if `PandaDoc:workspace_metadata_fields_list` shows one. Put a document you cannot place under
"unclassified" rather than dropping it, and say how many of each kind you left out.

### Step 2: Confirm each one is genuinely signed

For each candidate, `PandaDoc:documents_details_get` and check `recipients[]`: at least one entry with
`recipient_type: "signer"` and a non-null `signature_date`.

A document flipped with `PandaDoc:documents_status_change` reads `Completed` with `date_completed` set, but every
`signature_date` is `null` and signature fields are `is_filled: false`. It is not a signed contract. Either
exclude it or list it separately as manually completed.

### Step 3: Pull metadata

Use `PandaDoc:documents_metadata_batch_get` for 1–40 documents at a time rather than a call each. Pass
`field_keys` when you only need some of the fields. Before you pass a key, confirm it with `PandaDoc:workspace_metadata_fields_list` (`q` matches the key). Keys are case-sensitive. The fields listed above are examples, and a workspace can have custom fields that are not on that list.

Handle the per-document `status`. Two of them are retryable: `extraction_pending`, once after
`retry_after`, and `internal_error`, once for that document on its own. The rest are terminal —
`extraction_not_started`, `extraction_failed`, `not_found`, `access_denied` — and so is a retry that
comes back the same way. Record those contracts with their terms marked unavailable rather than
dropping them silently.

### Step 4: Add value

`PandaDoc:documents_details_get` → `pricing.total`, currency from `pricing.tables[].currency` — or from
`pricing.quotes[].currency` when `tables` is empty, which is how a Quote-block document reports it.
Reading only `tables` drops the currency on those, and an unlabelled amount is worse than none.

**Never `grand_total`** — observed as `0 PLN` on a document worth 200,000 USD. Currency varies per document,
so do not total across currencies; subtotal per currency instead.

### Step 5: Build the register

One row per contract: counterparty, document name, agreement date, signature date, value with currency, and
the term flags that are set. The table has exactly one row per contract you found. Never pad it: no blank or
placeholder rows, and no spreadsheet pre-sized to a round number of rows. Omit flags that are false rather than listing nine "no" columns, and do not
mention the omitted ones anywhere else: "X is not set" is an extracted value too. Mark the
extracted values **in the table itself**, not only in a note after it: add a status column (for example
"Extraction: unconfirmed") or tag each extracted cell. A caveat that appears only below the table does not
count.

Then, in plain words:

- how the candidate set was built, and the exact search terms if you used any
- that extracted values are **AI-derived with `acceptance_status: pending`**, not human-reviewed. Every
  extracted value in the row is unconfirmed (counterparty, signer, dates and terms alike), not only some of them
- how many contracts had no extraction available
- that the register is **best-effort, not exhaustive**, if a search was involved

### Optional: the signed PDF of a row

Only on request. `PandaDoc:documents_download` returns a short-lived PDF link, valid for a few minutes. A completed document gives the signed PDF. A document that is not completed gives an unsigned PDF that can still change, and you must say so. If the response is `processing`, poll per `retry_after_seconds`, up to 10 tries. Do not forward the link to others. (Carried from the tool schema, not re-verified live.)

---

## Usage examples

```txt
@pandadoc-contract-register — build me a register of everything we've signed this year with values and key
terms
```

```txt
@pandadoc-contract-register — find every contract with Acme Corp and show each one's status and terms
```

---

## Troubleshooting

### A customer I know we have contracts with returns nothing

The search term did not appear in those documents. Metadata cannot be filtered, so the only entry point is
full text. Try the legal name, the trading name and the email domain, and say what you tried.

### Metadata comes back `extraction_not_started`

The document is not completed. Extraction only runs on completed documents. Nothing to do but wait.

### `documents_metadata_get` is not a tool

It does not exist on the MCP server. Use `PandaDoc:documents_metadata_batch_get` with a one-element
`document_ids`.

### Every field says `pending`

Expected — that is the default `acceptance_status`. It means nobody has reviewed the extraction. Report the
values with that caveat rather than suppressing them.

### Value is missing or 0

Contracts without a pricing table genuinely have no value in PandaDoc. If you see 0 on a contract you know
is worth something, you read `grand_total` instead of `pricing.total`.

### A contract in the register turns out not to be signed

Check `recipients[].signature_date`. `Completed` status alone does not mean signed — it can be set manually.
