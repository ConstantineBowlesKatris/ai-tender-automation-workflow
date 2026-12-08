# AI-Assisted Tender Monitoring Pipeline

An end-to-end workflow that finds relevant public tenders every day, screens them with AI, gets a management decision by email, and keeps the bid team and a central register up to date, with almost no manual work.

**Status:** built, tested and running daily in production. Document retrieval (stage 3) is in testing.

![Data flow diagram](ai-tender-pipeline-dfd.svg)

---

## The problem

Public procurement portals publish dozens of new notices every day. Checking them by hand meant:

- reading through many irrelevant notices to find the few worth bidding on
- forwarding candidates to management and chasing replies by email
- keeping a tender register up to date manually
- downloading tender documents one by one from the e-procurement platform

It was slow and repetitive, and relevant tenders could be missed or found late.

## The solution

A pipeline in four stages that combines a scheduled AI agent with low-code automation:

| Stage | What happens | Tools | Status |
|---|---|---|---|
| **1. Discovery & AI screening** | A scheduled Claude task reads new notices from saved portal searches, filters out those below a value threshold, out of scope or duplicated, ranks the rest into strategic-fit tiers, and writes a structured JSON file to cloud storage. | Claude (scheduled task), cloud storage | ✅ Production |
| **2. Approval** | Power Automate picks up each new file, adds the notices to a candidate list and emails management one approval card per notice. Approve / Reject is done inside the email. | Power Automate, Excel, Outlook | ✅ Production |
| **3. Register & team update** | Approved tenders go into a central register. A daily digest email goes to the bid team, and only when there is something new. | Power Automate, Excel | ✅ Production |
| **4. Document retrieval** | The next day, an AI task downloads the full document set of each approved tender from the public platform page and saves it, extracted, in a named folder. | Claude, cloud storage | 🧪 Testing |

The final **bid / no-bid decision** stays with people: the bid manager reviews the documents and agrees the go-ahead with management.

## Design choices

- **The AI never edits the spreadsheets directly.** It only writes JSON files, and Power Automate is the only thing that writes to Excel. This keeps the data consistent and makes every AI run auditable.
- **One approval per notice, inside the email.** Management can decide from their phone without opening any system.
- **No empty notifications.** The daily digest is skipped when nothing was approved.
- **Duplicates removed at the source.** Notices are matched on ID, title, contracting authority and deadline before anyone sees them.
- **A human makes the final call.** Automation handles finding and admin; the people with the expertise decide whether to bid.

## Tech stack

- **Claude**: scheduled AI tasks for screening, ranking and document retrieval
- **Microsoft Power Automate**: file triggers, approval emails, register updates, daily digest
- **Excel on cloud storage**: candidate list and tender register
- **Outlook**: approvals and notifications

## Results

- **~1,000 procurement notices screened per week**, automatically
- **Daily screening cut from ~2 hours to ~10 minutes** (over 90% less time, roughly 9 hours saved per working week)
- Every decision is recorded in one register, with a full history
- The bid team gets one short daily summary instead of scattered emails
- Faster reaction to new tenders, with fewer missed opportunities

---

*Designed and built by [Constantine Bowles Katris](https://www.linkedin.com/in/constantine-bowles-katris-682823222/). Company-specific details, filtering rules and names have been left out.*
