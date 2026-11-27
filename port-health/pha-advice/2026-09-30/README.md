# PHA Advice Signal
**Version Snapshot: 2026-09-30**

The **PHA Advice** signal tells traders and forwarders the indicative outcome of a Port Health Authority (PHA) check. This is advice, not a final decision. If issues are found, it gives a short reason that can be shown straight to the user. It can also carry a longer comment.

This is a minimum first version. It is meant to get feedback flowing, and more structure will be added in later versions once the PHA's checks are agreed.

## Fields

| Field | Requirement | Type | Description |
| :--- | :--- | :--- | :--- |
| `occurred_at` | **Required** | String (date-time) | When the PHA issued the advice, as an ISO 8601 timestamp (e.g., `2026-09-30T10:15:00Z`). |
| `outcome` | **Required** | String | `no_issues` or `issues_found`. The outcome is indicative, not a final decision. |
| `reason` | **Required if `issues_found`** | String (1–200 chars) | A short summary of the issues found, written so it can be shown to the user as it is (e.g., `EHC signature missing`). Can also be sent with `no_issues`, for example to add a note. |
| `comments` | Optional | String | Free-text detail that adds to the `reason`. See [What to include in comments](#what-to-include-in-comments). |

Any other fields are allowed and are not validated.

## What to include in comments

For now, details of the issues found go in `comments` as free text. This is guidance, not a requirement. Where it applies, it helps to say:

* **Which consignment data is wrong:** where the problem is in the Consignment signal, ideally as the path to the field (e.g., `/includedConsignment/0/consignor/name`).
* **Which EHC:** the EHC's `issuer_ref`, which is its certificate number (e.g., `EHC-EU-2026-000124`). `issuer_ref` doesn't have to be unique, so if more than one uploaded document has the same certificate number, give the document's `local_ref` too.
* **Which supporting document:** the document's `local_ref`. Supporting documents don't have an `issuer_ref`, but each `local_ref` is unique, so it identifies the document exactly.
* **What the trader needs to do:** for example, correct the data and resubmit, or upload a new document.

## Structured fields

The PHA can choose to send structured fields as well as `comments`, for example a list of issues with a reference for each one. Any extra fields are accepted and are not validated, so the PHA can decide what structure suits its checks. Structured fields should add to `comments`, not replace it, so that every recipient can still read the details.

## Correlation ID (required)

This is an event signal type, so each signal **must** be sent with a `correlation_id` in the submission wrapper, set to the `signal_id` of the Consignment signal the advice is about. Requests containing an event without a `correlation_id` are rejected (400), and a `correlation_id` that isn't found in the same ISN fails with `invalid_correlation_id`.

Correlate to the Consignment directly, not to the EHC Available or other event it responds to (correlation is only one level deep). To refer to a particular EHC or document, see [What to include in comments](#what-to-include-in-comments).

See [example.md](./example.md) for full examples.
