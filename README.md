# Building a Safe, Low-Cost SMS System with Twilio

## Overview

I built the SMS system for a job platform on two Twilio products: **Twilio Verify** for phone verification codes, and **Twilio Programmable Messaging** for a contact card and weekly job alerts.

Sending a text is one API call. The real work was making every text cheap, safe from fraud, sent exactly once, and watched by alerts that catch silent failures.

> **The highlight:** I found a hidden gap in how our job alerts were billed. They ran 140 to 224 characters, and Twilio bills anything over 160 as two messages. I took ownership of the fix from finding to production, and I was recognised for it.

## At a Glance

| The problem | What I built | The result |
| --- | --- | --- |
| Alerts ran 140 to 224 characters, and any alert over 160 was billed as two messages. | Traced how Twilio bills, then gave each alert a 160-character budget: a shorter greeting and a length cap on job links. | Every alert now fits in **one billable segment**. |
| Bots can request codes to expensive foreign numbers and run up the bill (SMS pumping). | A per-account limit stored in Redis, plus a rule that only accepts US numbers. | At most **2 codes per account every 10 minutes**, and no texts to numbers outside the US. |
| A double tap, a shared phone number or a crash could send the same contact card twice. | A database "claim" that only one request can win. | Exactly **one card per phone number**, guaranteed by the database. |
| Users who reply STOP must never get another text. | Twilio Advanced Opt-Out, a signed webhook, and one shared do-not-text list. | Opt-outs take effect **within seconds**, across every part of the system. |
| Failed texts are silent: no error, no complaint, nobody knows. | Alerts in Sentry and Slack, plus a daily job that checks every user got their card. | Problems reach the team **before users notice them**. |

## How It All Fits Together

**Nothing talks to Twilio directly.** Every text, from any part of the system, passes through one set of checks in our backend first. Twilio reports opt-outs back, and real failures land in Sentry and Slack.

![SMS architecture: every text passes through our checks before reaching Twilio](images/architecture.png)

## How I Found a Hidden Billing Gap

**The gap.** I noticed our job alerts ranged from 140 to 224 characters. Every one was delivered and nothing showed an error. But every alert over 160 characters was billed as two messages.

**How Twilio bills.** To find the cause, I traced the whole path: our backend fetches a job from the job service, builds the alert and hands it to Twilio. Twilio bills per **segment** of 160 characters. One character over, and the text is split into two segments, billed as two messages.

```text
160 characters  →  1 segment   →  billed once
161 characters  →  2 segments  →  billed twice
```

**The fix: a character budget.** Most of the alert is fixed text, so I treated 160 characters as a budget. A shorter greeting freed up room, and job links got a length cap. A too-long link is trimmed and given a short timestamp, so every link stays unique. **Every alert now fits in one segment, and none is billed twice.**

## Webhooks: Letting Twilio Talk Back

Sending a text is only half the story. Two webhooks let Twilio tell us what happened next. Each one checks Twilio's signature first, so nobody else can fake a call.

| Webhook | Twilio tells us | What we do |
| --- | --- | --- |
| **Opt-out** (Twilio Advanced Opt-Out) | A user replied STOP or START | STOP adds the number to our do-not-text list. START lifts only the STOP block; a dead or non-US number stays blocked. |
| **Delivery status** (rolling out) | Whether the contact card reached the phone | Phone unreachable: resend daily, up to 3 tries. Blocked, unknown or landline: block the number. Anything else: alert the team. |

## Idempotency: Every Message Exactly Once

Twilio can call a webhook twice or out of order, and users can tap a button twice. So every step is safe to repeat:

- **Contact card:** PostgreSQL allows one card row per phone number. If two requests race, only one wins the claim and sends. A failed send releases the claim so a retry can try again.
- **Opt-outs:** one do-not-text row per number, so a repeated STOP changes nothing.
- **Delivery status:** a status only moves forward. A duplicate or late callback, like "sent" arriving after "delivered", is ignored.
- **Job alerts:** each send is acknowledged to the job service, so the same job never reaches the same user twice.

## Monitoring: Finding Gaps Before Users Do

- **Only real failures alert.** Expected outcomes, like opt-outs and landlines, are logged quietly. Real failures go to Sentry, which posts to Slack, grouped by reason.
- **A daily self-check.** A job compares who should have a contact card with who has one. It flags missing cards and sends that died halfway.
- **No private data in logs.** Twilio errors are stripped to their code, and phone numbers are masked like `+1******1234`.

## What I Learned

1. **Cost bugs don't throw errors.** The over-length alerts were all delivered. Learn how you're billed before you write the message.
2. **Let the database enforce "exactly once".** One unique rule beats any code that tries to dodge race conditions.
3. **Check outcomes, not just errors.** A daily job that compares who should have a contact card with who has one catches silent failures.

**Built with:** Python, FastAPI, SQLModel, PostgreSQL, Redis, Twilio Verify, Twilio Programmable Messaging, Twilio Advanced Opt-Out, Firebase Authentication, AWS S3, Sentry, Slack, libphonenumber.
