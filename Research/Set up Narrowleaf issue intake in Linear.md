---
description: How to create, verify, and remove the lightweight Narrowleaf issue intake template in Linear.
created: 2026-12-09T06:23:28-06:00
modified: 2026-12-09T06:24:21-06:00
type: research
---

# Set up Narrowleaf issue intake in Linear

New Narrowleaf issues start in Backlog with the problem or desired outcome, why it matters, and any evidence. Add acceptance criteria, verification, and dependencies when you groom the issue.

## Create the template

1. Open [Narrowleaf team templates](https://linear.app/lost-gradient/settings/teams/NL/templates). You can also get there from the Narrowleaf team menu through **Team settings**, then **Templates** under **Workflows**.
2. Under **Issue templates**, pick **Create new issue template**. If the team already has templates, use the plus button in the issue templates list. Choose **Standard**.

![[Narrowleaf intake template type.jpg|900]]

### Fill in the editor

- Set **Template name** to `Narrowleaf intake`.
- Set **Template description** to `Capture new Narrowleaf work in Backlog. Add execution details during grooming.`
- Leave **Issue title** blank. Paste the text below into **Issue description**.
- Under **Default properties**, select the **Narrowleaf** team and **Backlog** status. Leave project, priority, assignee, and labels blank.
- Click **Create**. The screenshot shows the saved editor, where the button is labeled **Save**.

```markdown
## Problem or desired outcome

What happened, or what should change?

## Why it matters

Who is affected, and how?

## Evidence (optional)

Add reproduction steps, screenshots, examples, or links if available.
```

![[Narrowleaf intake template editor.jpg|900]]

## Set and verify the default

1. Back on **Team templates**, find **Default issue template** below the issue templates list.
2. Set both **Issues created by team members** and **Issues created by non-team members** to **Narrowleaf intake**.
3. Check that both selectors show **Narrowleaf intake**. Open Linear’s new issue composer, select the Narrowleaf team, look for the three intake sections and **Backlog**, then close the composer without submitting a test issue.

The screenshot shows where the selectors are before setup. The second screenshot shows **Narrowleaf intake** in the dropdown.

![[Narrowleaf intake team settings.jpg|900]]

![[Narrowleaf intake default selector.jpg|900]]

## Add execution details during grooming

Use the [Narrowleaf Definition of Ready](https://github.com/stevekinney/narrowleaf/blob/main/documentation/definition-of-ready.md) and [issue template](https://github.com/stevekinney/narrowleaf/blob/main/documentation/linear-templates.md) to turn the intake report into an implementation issue. Keep the original evidence, add testable acceptance criteria and named verification commands, and record dependencies as Linear blockers. If the issue belongs to a project with a shared contract, add the contract check during grooming.

## Remove the template

1. On **Team templates**, set either default selector using **Narrowleaf intake** to **None**.
2. Find **Narrowleaf intake** under **Issue templates**. Open the row’s three-dot menu and choose **Delete**. In the confirmation dialog, check the template name and click **Delete** again.
3. Verify that the template row has disappeared and both default selectors show **None**.

![[Narrowleaf intake delete menu.jpg|900]]

![[Narrowleaf intake delete confirmation.jpg|900]]
