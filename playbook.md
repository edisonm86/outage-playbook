# Outage playbook template

Replace the text in [brackets] with your own details. The time targets are starting points to adjust for your team.

The examples use Larkfield Academy, a fictional online school.

## Severity

| Level | Meaning | Example | First message | Updates |
|---|---|---|---|---|
| 1 | Nobody can use the service, or data may be exposed | The course site is offline after a vendor breach | 15 minutes | Every 30 minutes |
| 2 | A key feature is down, or many users are affected | Video lessons won't play in any course | 30 minutes | Every hour |
| 3 | Minor problem with a workaround | Certificates won't download in one browser | Same day | When something changes |

If you're unsure, pick the higher level. It's easy to lower later.

## Roles

One person can hold more than one role on a small team, but every role needs a name.

| Role | Responsibility | Primary | Backup |
|---|---|---|---|
| Incident lead | Sets the severity, makes decisions, closes the incident | [name] | [name] |
| Investigator | Finds the cause, works with the vendor | [name] | [name] |
| Communicator | Writes and sends every update | [name] | [name] |

**Example:** at Larkfield, the support manager leads, a systems administrator investigates, and a support specialist sends updates. The administrator is also the backup lead.

## Steps

### 1. Confirm
- Reproduce the problem on a second account or device.
- Save the exact error, the time, and a screenshot.
- Find the edges: who is affected, and what still works?

**Example note:** "10:42 AM. Video lessons show 'Playback error 3' on two accounts and two browsers. Text lessons and quizzes work."

### 2. Find the owner
- Check recent changes on your side.
- Check the status pages for the service and anything it depends on.
- Open a vendor ticket if the problem is theirs, and record the ticket number.

**Example:** the course site's status page is green, but the video host reports errors. The video host owns this one.

### 3. Communicate
- Send the first message before you know the cause.
- Send updates on schedule, even if the update is "still investigating."

### 4. Contain and work around
- Pause scheduled jobs and bulk changes that could make things worse.
- If a security issue is possible, preserve logs and bring in [security contact] before changing anything.
- Give users another way to work if there is one.

**Example:** learners are pointed to lesson transcripts while videos are down.

### 5. Verify and close
- Test the fix with a normal user account, not an admin one.
- Send the resolved message.
- Schedule the postmortem within [five] working days.

## Messages

### First message

> We're looking into a problem with [service]. [What users will see.] [What still works] is not affected. Next update by [time].

**Example**

> We're looking into a problem with video lessons. You may see "Playback error 3" when you press play. Text lessons and quizzes are not affected, and transcripts are available under each video. Next update by 12:00 PM.

### Update

> [Service] is still affected. [What we know now.] [What to do in the meantime.] Next update by [time].

**Example**

> Video lessons are still down. Our video provider has found the fault and is working on a fix. Please keep using the transcripts for now. Next update by 1:00 PM.

### Resolved

> [Service] is working again as of [time]. The cause was [one plain sentence]. If you still have trouble, contact [support contact].

**Example**

> Video lessons are working again as of 12:35 PM. The cause was a fault at our video provider. If you still have trouble, refresh the page, then contact the help desk.

### If data may be involved

Share only what the vendor has confirmed, and have [privacy or legal contact] approve the message.

> [Vendor] has told us about a security incident affecting [service]. They have confirmed [facts]. They are still investigating [unknowns]. Be careful with messages that mention [service] and ask you to sign in or share personal information. We'll write again when we know more.

**Example**

> The provider of our course site has told us about a security incident. They have confirmed that someone gained access to part of their system. They are still investigating whether any learner information was involved. Be careful with messages that mention your courses and ask you to sign in or share personal information. We'll write again when we know more.
