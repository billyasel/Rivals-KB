---
site: attio
source_url: https://attio.com/help/reference/workspace-settings-billing/manage-members-and-admins
crawled_at: 2026-07-06T23:07:54Z
---

- [Help](https://attio.com/help)

/

- [Reference](https://attio.com/help/reference)

/

- [Workspace settings & billing](https://attio.com/help/reference/workspace-settings-billing)

/

- Manage members, admins, and teams


Table of Contents

Member access levelsManage membersManage teamsView workspace admins and members (for non-admins)FAQ

Available on all plans.

Only **admins** can manage members, admins, and teams.

Set up your workspace for effective collaboration by inviting members, assigning admin permissions, and organizing teams.

## Member access levelsCopy link

Members in your workspace have one of two access levels:

- **Admin:** Admins manage the workspace at an account level. This includes workspace settings, billing, member and team management, and other workspace-wide controls.

- **Member:** Members work within the workspace but do not have access to workspace-level settings. Their ability to view and manage data depends on the access permissions granted to them.


Email content is private from both admins and members by default but [can be shared](https://attio.com/help/reference/email-calendar/sharing-emails) at the record or workspace level. Learn more about [sharing and permissions in Attio](https://attio.com/help/reference/productivity-collaborating/sharing-and-permissions).

### Admin-only permissionsCopy link

Workspace admins have additional permissions that are not available to regular members. Admins can:

- [Manage workspace settings and billing](https://attio.com/help/reference/workspace-settings-billing), including updating workspace details and changing the plan

- Manage members, including inviting, removing, suspending, and changing access levels

- Manage teams, including creating teams and updating team membership

- Install and manage apps and workspace integrations

- Access advanced security and export features, such as [full workspace exports](https://attio.com/help/reference/imports-exports/back-up-your-workspace-data) and [Enterprise security controls](https://attio.com/help/reference/workspace-settings-billing/attio-plans-and-features#enterprise-plan)

- View and manage all objects, lists, workflows, sequences, and dashboards in the workspace, even if they have not been explicitly granted access


## Manage membersCopy link

### Invite new membersCopy link

Admins can invite new members at any time by following these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**, and click **Invite**.

3. Enter the new member’s email address, choose their access level, optionally add them to teams, and click **Send invite**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F888x534%2Fbe02423815%2Finvite-members.png&w=3840&q=75)

**Note:** The maximum number of active + invited members in your workspace cannot exceed the number of [seats on your subscription](https://attio.com/help/reference/workspace-settings-billing/billing-and-payments#add-and-remove-seats). If you need more seats, you’ll be prompted to purchase them.

To replace a current member with a new one without adding another seat, first suspend the active member who no longer needs access. Then, invite the new member.

### Resend or revoke an inviteCopy link

Admins can resend or revoke invites by following these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**, then click the **⋮** icon next to a pending invite.

3. Click **Resend invite** to send them the email invitation again, or **Revoke invite** to revoke their ability to redeem the invitation. You can also **Copy invite link** to share the invite redemption link with the invitee.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F816x564%2F24dd318e0b%2Frevoke-invite.png&w=3840&q=75)

### Make a workspace member an adminCopy link

Admins can make other workspace members admins by following these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**.

3. Click the **⋮** icon next to the member’s name.

4. Select **Make workspace admin**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F816x564%2Fa9a8ad034f%2Fmake-workspace-admin.png&w=3840&q=75)

### Suspend a memberCopy link

Workspace admins can suspend workspace members to remove their access to the workspace.

**Important:** Suspending a member frees up their seat, even when you choose to retain their email and calendar data. If you don't plan to fill that seat with someone else, [update your seat count](https://attio.com/help/reference/workspace-settings-billing/billing-and-payments#add-and-remove-seats) to avoid being billed for the unused seat.

To suspend a member, follow these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**.

3. Click the **⋮** icon next to their name and select **Suspend from workspace**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F816x564%2F81aceb8749%2Fsuspend-from-workspace.png&w=3840&q=75)

4\. Optionally, enable **Retain email data** to keep the member's synced emails and calendar events accessible in Attio after suspension. If you enable this option:

- Select the mailboxes you want to retain. Only mailboxes that match a [verified domain](https://attio.com/help/reference/workspace-settings-billing/security/verify-a-domain) on your workspace are eligible.

- Select an **Email access handler**: an active workspace member who will manage access requests for the suspended member's emails. This does not count toward the handler's own synced mailbox limit.

- Confirm the acknowledgment that you have the appropriate legal basis to retain this data.


5\. Click **Confirm & suspend**.

![Suspend member confirmation modal with option to retain email data](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F1151x774%2F3d0a7ce8e8%2Fsuspend-member-with-retain-emails-option.png&w=3840&q=75)

**Note:** The option to retain email data for suspended members is available on Plus, Pro, and Enterprise plans.

#### How does suspending a member impact data?Copy link

When you suspend a member, they can no longer log into the workspace. The following always applies, regardless of whether you choose to retain their email and calendar data:

- Companies and people records created from their synced accounts will remain in the workspace.

- Any active sequence recipients where they were the sender will be automatically exited from the sequence.

- If the member currently handles email access for other suspended members' mailboxes, you'll be prompted to assign a new handler before completing the suspension.


**If you don't retain their email and calendar data:**

- Emails and calendar events they synced will be deleted, except calendar events associated with call recordings, which will remain.

- [Communication intelligence data](https://attio.com/help/reference/managing-your-data/enriched-data) from their synced accounts will be removed.


**If you retain their email and calendar data:**

- Their synced emails and calendar events remain in Attio. Workspace members can request access to these emails through the email access handler you assigned.

- Communication intelligence data from their synced accounts remains visible. Suspended members are clearly identified as suspended in communication intelligence views.

- You can update which mailboxes are retained, change the email access handler, or remove retained data at any time from the member’s page in **Workspace settings**.


### Reactivate a memberCopy link

Workspace admins can reactivate suspended workspace members to restore their access to the workspace. To reactivate a suspended member, follow these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**.

3. Find the suspended member.

4. Click the **⋮** icon and select **Reactivate user**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F816x596%2Fdfa872dd2d%2Freactivate-user.png&w=3840&q=75)

### End user sessionsCopy link

On the Enterprise plan, admins can end user sessions to log users out remotely by following these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**.

3. End all sessions or the current session:

   - To end all sessions, click the **⋮** icon next to their name and select **End workspace sessions**.

![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F816x564%2Fedd27022d6%2Fend-workspace-sessions.png&w=3840&q=75)

- To end the current session, click the member's name, scroll to **Active sessions**, click the **⋮** icon, and select **End this session**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F1716x612%2F0f5c72af01%2Fend-session.png&w=3840&q=75)

#### View and manage member accountsCopy link

To view connected accounts for workspace members, or to manage retained mailboxes for a suspended member, see [View and manage member accounts](https://attio.com/help/reference/workspace-settings-billing/view-and-manage-member-accounts).

## Manage teamsCopy link

Teams make it easy to organize groups of members, assign access, and collaborate more efficiently.

**Note:** Teams are available on Attio’s Pro plan with a limit of 10 teams, and Attio’s Enterprise plan with no limit. [Learn more about plans and pricing](https://attio.com/pricing).

### How to use teamsCopy link

Teams help you manage access for groups of people across your workspace. They’re especially useful when multiple users need the same level of visibility or control.

You can use teams to manage access to:

- [Objects](https://attio.com/help/reference/managing-your-data/objects/manage-access-to-objects)

- [Lists](https://attio.com/help/reference/managing-your-data/lists/lists-access)

- [Workflows](https://attio.com/help/reference/automations/workflows/manage-workflows)

- [Dashboards](https://attio.com/help/reference/managing-your-data/dashboard-and-reports/dashboards)

- [Sequences](https://attio.com/help/reference/automations/sequences/manage-sequences)


Teams can also be used in filters across record views, list views, reports, the **Calls** page, and workflow blocks. To filter by team:

1. Select a user type attribute or field.

2. Choose **Teams**, then pick **contains** or **not contains**.

3. Select the team you want to include or exclude.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F1410x1050%2F29fcfd5169%2Ffilter-report-by-team.png&w=3840&q=75)

### Create and configure a teamCopy link

Admins can create a new team with these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**, then click over to the **Teams** tab.

3. Click **\+ New team**.

4. From the **Configuration** tab, enter a team name, description, and select an avatar from the available options.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F1512x900%2Fd1b2fd8c21%2Fcreate-and-configure-team.png&w=3840&q=75)

### Add members to teamsCopy link

There are multiple places admins can add workspace members to teams:

- From the **Members and teams** page and **Members** tab, click the **⋮** icon next to a member’s name and select **Add to team**.

- When inviting a new workspace member, use the **Add to team** option.

- When viewing an individual member page, under **Teams**, add them to a team from the **⋮** icon.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F816x564%2F447a23e639%2Fadd-to-team.png&w=3840&q=75)

**Note:** A workspace member can be in multiple teams.

### Remove a member from a teamCopy link

Admins can remove a member from a team by following these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**, then click over to the **Teams** tab.

3. Click the team you want to remove the member from, then click over to the **Members** tab.

4. To the right of the team member you want to remove, click the **⋮** icon and select **Remove from team**.

5. Click **Confirm** to remove them from the team. This will revoke their access to any content shared with the team.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F1512x900%2F8067b18277%2Fremove-member-from-team.png&w=3840&q=75)

### Delete a teamCopy link

Admins can remove a member from a team by following these steps:

1. Click your workspace name and select **Workspace settings**.

2. Go to **Members and teams**, then click over to the **Teams** tab.

3. From the **Configuration** tab, click **Delete team**.

4. Deleting a team is permanent and cannot be undone. When you delete a team, all access previously granted to that team will be revoked, and any filters using that team will no longer work. To confirm, click **Permanently delete team**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F1512x900%2Fc307241832%2Fdelete-team.png&w=3840&q=75)

## View workspace admins and members (for non-admins)Copy link

If you are not an admin, you can still open the **Members** page in **Workspace settings** to see who the admins are in your workspace, along with their email addresses. This helps you know who to contact if you need a change that only admins can make. You can also see all other workspace members.

To view your workspace admins and members:

- Click your workspace name and select **Account settings**.

- Under **Workspace** in the sidebar, click **Members**.


![](https://attio.com/_next/image?url=https%3A%2F%2Fa.storyblok.com%2Ff%2F234930%2F2600x1236%2Fabcfca9b33%2Fnon-admin-members-page.png&w=3840&q=75)

## Frequently asked questions

### What happens when I delete a team used in filters?

Expand all

We use cookies to improve your experience. You can opt out of certain cookies. Find out more in our [privacy policy](https://attio.com/legal/privacy).

ContinueReject

reCAPTCHA

Recaptcha requires verification.

protected by **reCAPTCHA**
