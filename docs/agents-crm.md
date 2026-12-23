# Website enquiries → agents' CRM (Twenty)

Every website enquiry is still saved here first (`createLead`, unchanged). After
that, `lib/crm-forward.ts` posts a copy to the agents server, which creates a
Person (reused when the mobile already exists), an Opportunity (stage NEW,
source WEBSITE) and a Note in Twenty. Leads typed in by staff are not forwarded.

- **Never blocks the form.** Fire-and-forget; a failure is a `[crm]` log line.
  The lead is safe in this database.
- **Signed.** `X-Lead-Signature: sha256=HMAC(secret, "<unix ts>.<body>")` plus
  `X-Lead-Timestamp`. The receiver refuses stale (over 5 minutes), altered or
  replayed requests, caps the body at 16 KB and accepts 30 leads per 10 minutes.
- **Least privilege on the other side.** The receiver only ever creates records,
  and its Twenty key can write people, opportunities and notes only: no deletes,
  no settings. The website never holds a Twenty key.

## Deploying

1. Get the shared secret from the agents server (it is `LEADS_HMAC_SECRET` in
   sops `connectors.env`). Copy it over SSH, never through chat or email.
2. In `.env.local` on the website VPS:

   ```dotenv
   CRM_LEADS_URL=https://agents-vps.tail9b6dbf.ts.net/lead
   CRM_LEADS_SECRET=<the secret>
   ```
3. `npm ci && npm run build`, restart. No migration: no schema change.
4. Submit one test enquiry and check it appears in Twenty, then delete it there.

Unset either variable and forwarding is skipped; that is also the rollback.

