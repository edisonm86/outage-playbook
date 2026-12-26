# Postmortem: learners unable to sign in

*Fictional example. Larkfield Academy, its systems, and all figures are invented.*

**Severity:** 1 · **Date:** a Tuesday in March · **Duration:** 65 minutes

## Summary

Learners at Larkfield Academy couldn't sign in to the course site from 8:00 to 9:05 AM. The certificate used for single sign-on had expired. Installing a new one restored access.

## Impact

- About 120 learners couldn't sign in, based on 340 failed attempts in the sign-in logs.
- Anyone already signed in was unaffected.
- No data was lost or exposed.

## Timeline

| Time (AM) | Event |
|---|---|
| 8:00 | Certificate expires and new sign-ins start failing |
| 8:12 | First learner report reaches the help desk |
| 8:20 | Support reproduces the error on a test account and declares severity 1 |
| 8:26 | First message goes to learners and staff |
| 8:41 | Sign-in logs show the expired certificate |
| 9:05 | New certificate installed and sign-ins start working |
| 9:18 | Fix verified with a standard learner account |
| 9:22 | Resolved message sent |

## Root cause

The certificate had a one-year life and no automatic renewal. The only expiry reminder went to the mailbox of an employee who had changed roles, so nobody saw it.

## What went well

- The first message went out 14 minutes after the first report, before the cause was known.
- Testing with a standard account confirmed the fix from a learner's side.

## What didn't

- Learners found the problem before monitoring did.
- The investigator checked the course site first. Checking sign-in logs earlier would have saved time.

## Actions

| Action | Owner | Due |
|---|---|---|
| Send expiry alerts to a shared mailbox at 60, 30, and 7 days | Systems | 1 week |
| Add an automated sign-in test every 5 minutes | Systems | 2 weeks |
| List every certificate with its owner and expiry date | Systems | 1 month |
| Add "check sign-in logs" to the sign-in outage checklist | Support | 1 week |
