---
site: attio
source_url: https://attio.com/help/reference/automations/sequences/track-status-of-sequence-recipients
crawled_at: 2026-07-06T23:07:54Z
---

- [Help](https://attio.com/help)

/

- [Reference](https://attio.com/help/reference)

/

- [Automations](https://attio.com/help/reference/automations)

/

- [Sequences](https://attio.com/help/reference/automations/sequences)

/

- Track status of sequence recipients


Table of Contents

View and manage sequence recipientsEmail outbox

Available on pro and enterprise plans.

**All members** with [access to the sequence](https://attio.com/help/reference/automations/sequences/manage-sequences) can track recipients.

Monitor and manage each recipient's progress through your email sequence. You can view which steps have been sent and completed, see out‑of‑office replies, and know when exit criteria has been met.

## View and manage sequence recipientsCopy link

To view the progress of recipients and emails:

- Go to **Automations** \> **Sequences** in the left-hand sidebar.

- Select the sequence and navigate to the **Recipients** tab.

- Click a recipient to view their progress.


For each recipient, you can see who enrolled them, which steps have been completed and when, their current step, any replies received, automatic out-of-office replies detected, and whether [exit criteria](https://attio.com/help/reference/integrations-automations/sequences/create-a-sequence#exit-criteria) have been met.

When previewing a future scheduled email for a recipient, variables display their attribute path. The actual attribute values are only pulled in at the time of sending.

![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F2336x1770%2F981e594fc8%2Ftrack-recipients.png&w=3840&q=75)

### Pause, resume, or exit individual recipientsCopy link

While viewing an individual recipient, you can manually:

- **Pause** their sequence

- **Resume** a paused sequence

- **Exit from sequence** to stop all future emails


### Exit all recipients in bulkCopy link

If you want to stop emails for everyone currently enrolled, you can [disable the sequence](https://attio.com/help/reference/automations/sequences/manage-sequences#archive,-restore,-disable,-and-delete-sequences) and select the option to exit all active recipients. Disabling a sequence only provides the option to exit recipients entirely, not to pause them. It is not possible to pause or resume a sequence for multiple recipients at once.

Under **Insights**, you can see how many recipients are Active, Enrolled, or Exited. Recipients may be exited for several reasons, including meeting exit criteria, completing the sequence, unsubscribing, a [hard bounce](https://attio.com/help/reference/integrations-automations/sequences/understanding-email-bounces), or being manually exited by a workspace member.

### Out of office detectionCopy link

If an email sent from a sequence receives an automatic out of office reply, the recipient will automatically be paused in all sequences until the day after they will return, indicated in their email.

## Email outboxCopy link

Attio limits the frequency of emails sent from a single mailbox to [protect your deliverability](https://attio.com/help/reference/integrations-automations/sequences/email-deliverability-guide). During the delivery window set for a sequence, queued emails appear in the **Outbox**. [Learn more about email sending limits and the outbox](https://attio.com/help/reference/email-calendar/email-outbox).

We use cookies to improve your experience. You can opt out of certain cookies. Find out more in our [privacy policy](https://attio.com/legal/privacy).

ContinueReject

reCAPTCHA

Recaptcha requires verification.

protected by **reCAPTCHA**
