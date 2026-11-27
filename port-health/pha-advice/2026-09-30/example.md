# PHA Advice Examples

### No issues
The PHA's document check on the consignment found no problems.
```json
{
  "occurred_at": "2026-09-30T10:15:00Z",
  "outcome": "no_issues"
}
```

### Issues found (reason only)
The minimum when issues are found: a short reason that can be shown to the user.
```json
{
  "occurred_at": "2026-09-30T10:15:00Z",
  "outcome": "issues_found",
  "reason": "EHC signature missing"
}
```

### Issues found, with comments
Issues found, with more detail in `comments`. The comments say which consignment field, EHC (by `issuer_ref`) and supporting document (by `local_ref`) the issues are about (see the [README](./README.md#what-to-include-in-comments)).
```json
{
  "occurred_at": "2026-09-30T10:15:00Z",
  "outcome": "issues_found",
  "reason": "EHC and consignment details do not match",
  "comments": "The consignor name in the consignment (/includedConsignment/0/consignor/name) does not match the consignor on EHC EHC-EU-2026-000124. Please correct whichever is wrong and resubmit. The invoice (local_ref invoice-ACME-Test-Load) is illegible: please upload a clearer copy."
}
```

### Submission Wrapper
The content is sent inside the submission wrapper. `correlation_id` is required: set it to the `signal_id` of the Consignment signal.
```json
{
  "batch_ref": "pha-advice-2026-09-30",
  "signals": [
    {
      "local_ref": "pha-advice-ACME-Test-Load-001",
      "correlation_id": "3f2b8c1e-7d4a-4e9b-a6c2-5b1d0e8f9a47",
      "content": {
        "occurred_at": "2026-09-30T10:15:00Z",
        "outcome": "issues_found",
        "reason": "EHC signature missing"
      }
    }
  ]
}
```
