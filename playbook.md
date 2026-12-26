# Outage playbook template

Replace the text in [brackets] with your own details. The time targets are starting points to adjust for your team.

## Severity

| Level | Meaning | First message | Updates |
|---|---|---|---|
| 1 | Nobody can use the service, or data may be exposed | 15 minutes | Every 30 minutes |
| 2 | A key feature is down, or many users are affected | 30 minutes | Every hour |
| 3 | Minor problem with a workaround | Same day | When something changes |

If you're unsure, pick the higher level. It's easy to lower later.

## Roles

One person can hold more than one role on a small team, but every role needs a name.

| Role | Responsibility | Primary | Backup |
|---|---|---|---|
| Incident lead | Sets the severity, makes decisions, closes the incident | [name] | [name] |
| Investigator | Finds the cause, works with the vendor | [name] | [name] |
| Communicator | Writes and sends every update | [name] | [name] |

## Steps

### 1. Confirm
- Reproduce the problem on a second account or device.
- Save the exact error, the time, and a screenshot.
- Find the edges: who is affected, and what still works?

### 2. Find the owner
- Check recent changes on your side.
- Check the status pages for the service and anything it depends on.
- Open a vendor ticket if the problem is theirs, and record the ticket number.

### 3. Communicate
- Send the first message before you know the cause.
- Send updates on schedule, even if the update is "still investigating."

### 4. Contain and work around
- Pause scheduled jobs and bulk changes that could make things worse.
- If a security issue is possible, preserve logs and bring in [security contact] before changing anything.
- Give users another way to work if there is one.

### 5. Verify and close
- Test the fix with a normal user account, not an admin one.
- Send the resolved message.
- Schedule the postmortem within [five] working days.

## Messages

**First message**

> We're looking into a problem with [service]. [What users will see.] [What still works] is not affected. Next update by [time].

**Resolved**

> [Service] is working again as of [time]. The cause was [one plain sentence]. If you still have trouble, contact [support contact].
