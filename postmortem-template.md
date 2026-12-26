# Postmortem: [short title]

*The example lines describe a fictional video outage. Delete them when you fill this in. For complete examples, see the [sign-in outage](sample-postmortem.md) and the [vendor breach](sample-vendor-breach.md).*

**Severity:** [1 to 3] · **Date:** [date] · **Duration:** [time] · **Author:** [name]

## Summary
[Two or three sentences: what broke, who was affected, why, and how it was fixed.]

> **Example:** Video lessons wouldn't play for any learner from 10:30 AM to 12:35 PM. A fault at the video provider caused it, and the provider fixed it.

## Impact
[Users affected, features affected, and any data loss. Say what is measured and what is estimated.]

> **Example:** 85 learners saw a playback error (measured from site logs). Text lessons and quizzes kept working. No data was lost.

## Timeline
| Time | Event |
|---|---|
| *Example: 10:42 AM* | *Support reproduces the error on two accounts* |
| | |

## Root cause
[What failed, and why it was able to fail. Describe systems and processes, not people.]

> **Example:** The provider released a faulty update. We host every video with one provider, so there was nothing to switch to.

## What went well
> **Example:** Transcripts gave learners a way to keep working.

## What didn't
> **Example:** We checked our own site for 20 minutes before looking at the provider's status page.

## Actions
| Action | Owner | Due |
|---|---|---|
| *Example: add the video provider's status page to the outage checklist* | *Support* | *1 week* |
| | | |
