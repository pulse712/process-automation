# Finance Differently — Zoom Automation Project Work History

## Project Overview

**Client:** Shane / Differently Group (`shane@differently.au`)  
**Freelancer:** Sean Dinwiddie  
**Budget:** $500 AUD  
**Platform:** Freelancer.com  
**Goal:** Automate post-meeting workflow for Zoom (and eventually Microsoft Teams) meetings, generating AI-powered follow-up emails, handover notes, and GoHighLevel CRM entries.

---

## Tools & Platforms Involved

| Tool | Purpose |
|---|---|
| Zoom | Meeting recordings and transcripts |
| Make.com | Automation platform (orchestrator) |
| Claude (Anthropic API) | AI generation of emails and handover notes |
| Microsoft 365 / Outlook | Draft client email + send Vanessa's handover |
| GoHighLevel (GHL) | CRM — log meeting notes against contact |
| Microsoft SharePoint | (Planned) Store transcripts for team access |

---

## Key People

| Name | Role | Email |
|---|---|---|
| Shane | Client / Project Manager | shane@differently.au |
| Kat | Mortgage Broker (meeting host) | kat@fdly.au |
| Vanessa | Credit Analyst (receives handover) | vanessa@fdly.au |

---

## Chat History Summary

### July 7, 2026

- Project awarded at $500 AUD fixed price
- Full project scope shared by client:
  - Zoom workflow first, Teams second
  - Transcript → AI → client follow-up email draft in Kat's Outlook
  - Internal handover notes emailed to Vanessa
  - Meeting notes/tasks added to GoHighLevel
- Agreed to use **Make.com** as automation platform
- GHL data to be logged as a **note on the contact or opportunity**
- Trigger: meetings with title containing **"Debt-Free Formula"**
- Zoom and Teams both have cloud recording and transcription enabled
- Sean recommended **Claude** over ChatGPT for long transcript handling
- Zoom Server-to-Server OAuth app created: `FD Zoom Transcript Automation`
  - Account ID: `HGbp7jmGSuCQhOS4gG4ffw`
  - Client ID: `GEstE8kaQs6vRqma4zEHVg`
  - Client Secret: `PvXSjld1LlARB7C84sTQuop0yu2tMkL9`
- Make.com account set up (`shane@differently.au`) — Sean invited as member (`mindmagic.pluse@gmail.com`, surname Dinwiddie)
- Anthropic API key created (account name: "Kats Zoom Meeting Automation"):
  - `sk-ant-api03-REDACTED` *(key has been rotated — do not use)*
- Both AI prompts provided by client (see Prompts section below)
- Zoom webhook URL set up: `https://hook.us2.make.com/8n99kw38ocrhplrtsuehlgmtzpiobe5h`
- Webhook validated and Zoom app activated

### July 8, 2026

- Webhook endpoint URL corrected and re-validated in Zoom marketplace
- Zoom app fully activated and connected
- Sean began building Make.com scenario
- Kat's Outlook (Microsoft 365) connected to Make.com
- Outlook module 10 configured with placeholder subject/body — needs correct mapped values
- GHL API key provided: `pit-e03a2161-bbe5-44a7-905d-74c87e43afd3`
- Outstanding: Kat needs to re-authorise Outlook module 13 with **Send** permission
- Outstanding: GHL Location ID not yet provided

### July 9–10, 2026

- GHL API key confirmed: `pit-e03a2161-bbe5-44a7-905d-74c87e43afd3`
- Kat's Microsoft account re-authorisation requested for module 13 (Send permission)
- GHL Location ID path identified: Settings → Business Profile → Location ID

### July 14, 2026

- Shane returned after absence
- GHL API key re-confirmed, Kat completed her Outlook re-authorisation
- **Status at last message:** Waiting on GHL Location ID to complete the build

---

## Make.com Scenario — Module Analysis

### Scenario Flow

```
Zoom Meeting Ends (Webhook 2)
        ↓
HTTP 4 — Get Zoom OAuth Token
        ↓
[Filter: meeting title contains "Debt-Free Formula"]
        ↓
HTTP 5 — Fetch Recording metadata
        ↓
HTTP 6 — Download Transcript (raw text)
        ↓
        ├──→ HTTP 7 — Claude: Generate client email
        │         ↓
        │    Outlook 10 — Create Draft in Kat's inbox
        │
        └──→ HTTP 12 — Claude: Generate Vanessa handover
                  ↓
             Outlook 13 — Send email to Vanessa
                  ↓
             HTTP 22 — GHL: Search for contact
                  ↓
             HTTP 20 — GHL: Add note to contact
```

---

### Module-by-Module Status

#### Webhook 2 — Custom Webhook
- **Status:** Incomplete — no data detected yet
- URL: `https://hook.us2.make.com/8n99kw38ocrhplrtsuehlgmtzpiobe5h`
- Needs a real test meeting to fire, or use Zoom's "Send Test Notification"

#### HTTP 4 — Zoom OAuth Token
- **Status:** Correct
- `POST https://zoom.us/oauth/token`
- Auth: Basic (Base64 encoded ClientID:ClientSecret)
- Body: `grant_type=account_credentials`, `account_id=HGbp7jmGSuCQhOS4gG4ffw`

#### HTTP 5 — Fetch Recording Metadata
- **Status:** Broken — meeting ID and Bearer token not mapped
- Fix:
  - URL: `https://api.zoom.us/v2/meetings/{{2.payload.object.id}}/recordings`
  - Authorization: `Bearer {{4.data.access_token}}`

#### HTTP 6 — Download Transcript
- **Status:** Broken — URL is completely empty
- Fix:
  - URL: `{{5.data.recording_files[].download_url}}` (filter `recording_type = audio_transcript`)
  - Query param: `access_token = {{4.data.access_token}}`
  - Set Parse Response to **No** (want raw text)

#### HTTP 7 — Claude (Client Email)
- **Status:** Broken — prompt is placeholder, transcript not mapped
- Fix:
  - Replace placeholder with full client email prompt
  - Map transcript: `{{6.data}}` at end of prompt
  - Use Map body input method to avoid JSON escaping issues

#### Outlook 10 — Create Draft (Kat's inbox)
- **Status:** Mostly correct
- To: `kat@fdly.au` ✓
- Body fix: `{{7.data.content[].text}}`

#### HTTP 12 — Claude (Vanessa Handover)
- **Status:** Mostly correct — transcript not mapped
- Full Vanessa prompt is correctly in body ✓
- Fix: append `{{6.data}}` after `TRANSCRIPT:\n` in body

#### Outlook 13 — Send Email to Vanessa
- **Status:** Broken — 5 errors, all fields empty
- Root cause: missing Send permission on Kat's Microsoft connection
- Fix:
  - Kat re-authorises connection (accept Send permission)
  - To: `vanessa@fdly.au`
  - Subject: parsed from Claude output or `Credit Handover - {{2.payload.object.topic}}`
  - Body: `{{12.data.content[].text}}`

#### HTTP 22 — GHL Contact Lookup
- **Status:** Partially correct — wrong endpoint (creates instead of searches)
- Fix:
  - Method: `GET`
  - URL: `https://services.leadconnectorhq.com/contacts/search?query={{client_name}}&locationId={{location_id}}`
  - Remove body
  - Add Location ID once provided

#### HTTP 20 — GHL Add Note
- **Status:** Broken — completely empty
- Fix:
  ```
  Method: POST
  URL: https://services.leadconnectorhq.com/contacts/{{22.data.contacts[1].id}}/notes
  Headers:
    Authorization: Bearer pit-e03a2161-bbe5-44a7-905d-74c87e43afd3
    Version: 2021-07-28
    Content-Type: application/json
  Body:
  {
    "body": "{{12.data.content[].text}}"
  }
  ```

---

## Fix Priority Order

| Priority | Module | Action |
|---|---|---|
| 1 | Outlook 13 | Kat re-authorises with Send permission |
| 2 | HTTP 5 | Map meeting ID and Bearer token |
| 3 | HTTP 6 | Map transcript download URL + access token as query param |
| 4 | HTTP 7 | Replace placeholder prompt + map transcript |
| 5 | HTTP 12 | Map transcript into body |
| 6 | Outlook 13 | Map To, Subject, Body from Claude output |
| 7 | HTTP 22 | Change to GET search, add Location ID |
| 8 | HTTP 20 | Build out with contact ID + note body |
| 9 | All | End-to-end test with real Debt-Free Formula meeting |

---

## Outstanding Items (as of July 17, 2026)

- [ ] **GHL Location ID** — Shane to provide (Settings → Business Profile → Location ID)
- [ ] **Outlook module 13 re-auth** — Kat to accept Send permission in Make.com
- [ ] **Zoom meeting title format** — confirm exact format e.g. `Debt-Free Formula - John Smith`
- [ ] **HTTP 5** — map meeting ID from webhook payload
- [ ] **HTTP 6** — map transcript download URL
- [ ] **HTTP 7** — replace placeholder prompt with real client email prompt
- [ ] **HTTP 22** — switch to search endpoint
- [ ] **HTTP 20** — build out GHL note module fully
- [ ] **End-to-end test** — run with a real meeting recording

---

## AI Prompts

### Prompt 1 — Client Follow-Up Email (Kat's voice, for Outlook 10)

Used in HTTP 7. Generates a warm client-facing email after the Deep Dive meeting.

Key rules:
- Australian spelling, no em dashes, Kat's voice
- Light on numbers — directional only
- Reinforce Debt Free Formula lightly where it fits
- Compliance: no approval promises, no rate guarantees, no tax/legal advice
- Subject line: warm and clear
- Output: `Hi [first name],` ... `Kind regards, Kat`

### Prompt 2 — Internal Credit Handover (for Vanessa, Outlook 13)

Used in HTTP 12. Generates structured internal handover for credit analyst.

Key rules:
- Australian spelling, no em dashes, internal tone
- Short fragments, section labels in capitals
- Lead line: file type + biggest lender appetite check
- Numbers: loan-shaping only (no income/servicing)
- Separate NEEDS CONFIRMING from CLIENT TO DO / FD KAT TO DO
- Output format includes: SNAPSHOT, WHO THEY ARE, WHAT THEY WANT, LOAN & STRUCTURE, RED FLAGS, NEEDS CONFIRMING, DOCUMENTS TO CHASE, CLIENT TO DO, FD / KAT TO DO

---

## Security Notes

The following credentials were shared in plain text in the chat and should be rotated:

- Zoom Account ID / Client ID / Client Secret
- Anthropic API key
- GHL API key
- Kat's Zoom login credentials (email + password)

**Recommended action:** Regenerate all of the above immediately.

---

## Next Steps After Completion

1. Test Zoom workflow end-to-end with a real Debt-Free Formula meeting
2. Verify GHL note appears on correct contact
3. Verify Kat receives draft email in her Outlook inbox
4. Verify Vanessa receives handover email
5. Upgrade Make.com to Core plan (~$9 USD/month) once live
6. Begin Microsoft Teams workflow (same architecture, different trigger)
7. Consider SharePoint integration to store transcripts for team access
