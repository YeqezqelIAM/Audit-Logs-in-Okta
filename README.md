<h1>Audit Logs in Okta </h1>
Reviewing the Okta audit logs and reviewing administrative activity performed within the
environment. This provides visibility into our administrator actions, so we can monitor account
activity, investigate issues, and maintain compliance. <br />
<h2>Environments and Technologies Used</h2>
- Okta
<h2>Operating Systems Used </h2>
- Windows 11
<h2>All administrative logs for ourself. Demonstrates all activity I took within the environment. A
quick snapshot of 7 events out of the 49. </h2>
<p>
<img width="770" height="361" alt="Screenshot 2026-06-25 171952" src="https://github.com/user-attachments/assets/93491465-16ef-4215-b186-4ca12f6f0b73" 
>


---

## Security objective and validation plan

**Okta administrative audit log review.** The lab presents an IAM administrative workflow relevant to secure access and identity operations.

### Existing evidence

The original README describes: Reviewed administrative activity; seven-event snapshot from 49 described. The public rendered README contains 1 image element(s). Preserve original evidence after redaction; this addendum does not claim an additional verified result.

### Enhancement

Document event types, filters, actors, outcomes and investigation notes.

### Proposed reproduction and validation

1. Obtain approval for an isolated lab and disposable test accounts.
2. Inspect a controlled group-change event, actor, target, timestamp and outcome.
3. Capture pre-change and post-change state and correlate available audit events with the lab test.
4. Test an unapproved or unsupported case and record whether access is denied or routed for review.
5. Remove only temporary lab-created access/resources after approval; document cleanup.

| Control | Expected | Actual |
|---|---|---|
| Authorized test | Approved scope only | Not run |
| Negative test | Unapproved access not granted | Not run |
| Evidence | Relevant change and outcome traceable | Not run |
| Cleanup | Temporary lab access removed | Not run |

Keep screenshots free of personal identifiers, IPs, tenant IDs, phone numbers, credentials, authentication details and system secrets. Use least privilege. Record real outcomes, not illustrative expected results.
