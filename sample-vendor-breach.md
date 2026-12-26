# Postmortem: course site offline after a vendor breach

*Fictional example. Vendor breaches like this are regularly in the news, but Larkfield Academy, this incident, and all figures are invented.*

**Severity:** 1 · **Date:** a Wednesday in October · **Duration:** 3 hours 30 minutes

## Summary

Larkfield Academy's course site was offline from 1:10 to 4:40 PM. The vendor that hosts it had found an intruder in its systems and shut the service down to contain the breach. Larkfield couldn't fix the outage, so the work was keeping learners informed and handling what came after.

## Impact

- About 400 learners had no access to courses (estimated from a typical Wednesday).
- Assignments due that night were extended by 48 hours.
- The vendor later confirmed that learner names and course lists were viewed. It found no sign that passwords or payment details were.

## Timeline

| Time | Event |
|---|---|
| 1:10 PM | Course site stops loading |
| 1:16 PM | Automated check alerts support |
| 1:20 PM | Support confirms the outage on two networks and declares severity 1 |
| 1:25 PM | First message goes to learners and staff |
| 2:05 PM | Vendor says it took the service offline because of a security incident |
| 2:15 PM | Privacy lead joins, and the team saves its own access logs |
| 2:30 PM | Update sent with the confirmed facts and a warning about scam messages |
| 4:40 PM | Vendor restores the service and requires every user to reset their password |
| 4:55 PM | Support verifies courses, grades, and submissions with a standard learner account |
| 5:05 PM | Resolved message sent with reset instructions |
| Next day, 11:00 AM | Vendor confirms what was viewed |
| Next day, 1:30 PM | Learners told what was and wasn't involved |

## Root cause

An intruder got into the vendor's systems, and the vendor shut down the service to contain it. Larkfield had no control over either event. It did control its own preparation, and it had no plan for a vendor outage that was also a security incident.

## What went well

- The first message went out 15 minutes after the site went down.
- Messages stuck to what the vendor had confirmed, so nothing had to be corrected later.
- The scam warning went out the same afternoon, before anyone knew what had been viewed.

## What didn't

- No update went out between 2:30 and 5:05 PM. The playbook calls for one every 30 minutes.
- The forced password reset caught support off guard and brought in 60 tickets that evening.
- It took two and a half hours the next day to agree on wording for the data notice.

## Actions

| Action | Owner | Due |
|---|---|---|
| Set a 30-minute timer for updates during severity 1 incidents | Support | 1 week |
| Write a password reset guide that can be sent at short notice | Support | 2 weeks |
| Get a data notice template approved in advance | Privacy lead | 1 month |
| Ask the vendor how quickly it must report security incidents to customers | Vendor manager | 1 month |
