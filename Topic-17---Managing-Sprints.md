# How to Manage a Sprint in Jira Cloud

## Overview
In Jira, sprint management involves creating the sprint, defining its goal, selecting and prioritizing issues, starting and monitoring progress on the board, and completing the sprint by reviewing outcomes and handling any unfinished work—all within a focused 1–4 week time-boxed cycle.

## Prerequisites
- You’re working in a Scrum project
- You are a scrum master or a project leader
- You have Manage Sprints permission

## Time Estimate
5-10 minutes per sprint operation

## Steps

### Step 1: Create
To begin sprint planning, you need to create a sprint in your backlog.

1. Navigate to your Scrum project.
2. Open the Backlog view.
3. Click the Create sprint button.
<img width="437" height="53" alt="Screenshot_Create Sprint" src="https://github.com/user-attachments/assets/4e427179-e928-45f8-a6ab-7100309fad8b" />

4. A new sprint container appears above your backlog issues.
Note: Only users with the Manage Sprints permission can create sprints. If you don’t see the button, check your project permissions.

### Step 2: Plan
You define the scope and goal of the sprint before it begins.

1. Drag and drop prioritized issues into the sprint container.
2. Break down large issues into smaller, manageable tasks.
3. Assign issues to team members based on capacity and skill.
4. Click the ••• menu next to the sprint name and select Edit sprint.
5. Set a clear sprint goal that reflects the intended outcome (e.g., “Launch mobile login feature”).

Tip: A well-defined sprint goal helps the team stay focused and aligned throughout the sprint.

<img width="464" height="212" alt="Sprint Planning" src="https://github.com/user-attachments/assets/671ea473-d500-4199-91fb-a40624c40c4b" />

### Step 3: Start
You activate the board and begin tracking progress.

1. Click the Start sprint button.
2. In the dialog, enter:
* Sprint name
* Duration
* Start date
* End date
* Sprint goal
<img width="303" height="323" alt="Screenshot_Start sprint dialog" src="https://github.com/user-attachments/assets/c39560b3-64b0-4653-b73e-3bcd051448e2" />

3. Click Start to launch the sprint.
Best practice: Use consistent sprint durations (e.g., two weeks) to establish team rhythm and improve forecasting.

### Step 4: Work
During the sprint, the team collaborates to complete the selected issues.
- Use the Board view to track issue progress.
- Update issue statuses as work progresses.
- Hold daily stand-ups to identify blockers and adjust priorities.
- Collaborate through comments, attachments, and linked issues.

Tip: Encourage transparency and regular updates to keep the sprint on track.

### Step 5: Complete
Completing the sprint closes the time-box and transitions unfinished work.

1. Go to the Board view.
<img width="386" height="238" alt="Active Sprint Board" src="https://github.com/user-attachments/assets/5f35a532-0df6-4960-b85e-4b98fe22aa12" />

2. Click the Complete sprint button.
<img width="302" height="269" alt="Screenshot_Complete Sprint Button" src="https://github.com/user-attachments/assets/74f1dfb2-9898-4d8e-b475-a9ecce3e7db6" />

3. Jira will prompt you to move incomplete issues to:
> > > The next sprint (if available)
> > > The backlog
4. Sprint reports are generated automatically, including:
> > > **Sprint Report**: Completed vs. incomplete issues
> > > **Burndown Chart**: Remaining work over time
> > > **Velocity Chart**: Delivery rate across sprints
Note: Incomplete issues are never deleted. Jira will ask where to move any issues not marked as “Done.” 
You can:
- Move them to the next sprint (if one exists)
- Send them back to the backlog for future planning

After completing the sprint, Jira creates several reports to help you analyze performance:
- Sprint Report: Shows completed vs. incomplete issues
- Burndown Chart: Tracks remaining work over time
- Velocity Chart: Displays delivery trends across sprints

Let me know if you'd like this formatted for a specific platform or integrated into a larger document.

## Expected Result 
After you complete a sprint, it no longer appears in the Backlog view. However, you can still access all related data in the Reports section.

<img width="499" height="398" alt="Screenshot_Sprint Report" src="https://github.com/user-attachments/assets/22af585d-afae-4c20-9deb-cf6f6abbf64a" />

## Troubleshooting

**Problem:** You can't see the Create sprint button in the backlog.  
**Solution:** Check that your board is using the Scrum template and that you have the Manage Sprints permission. Only Scrum boards support sprints, and only users with the correct permission can create them.

**Problem:**  Incomplete issues disappeared after completing the sprint.
**Solution:** They haven’t been deleted—they were moved to the backlog or the next sprint. You can find them by checking the Backlog view or reviewing the Sprint Report under the Reports tab.

## Next Steps
- Conduct a Sprint Retrospective
> Hold a retrospective meeting with your team to reflect on the sprint. Use Jira reports (e.g., Sprint Report, Velocity Chart) to identify what went well, what didn’t, and what could be improved. Document action items and assign follow-up tasks directly in Jira.
- Plan the Next Sprint
> Review the backlog and prioritize issues for the upcoming sprint. Create a new sprint container, define a sprint goal, and begin planning based on team capacity and feedback from the retrospective.

Would you like a checklist or template for running retrospectives or sprint planning sessions next?


## Related Topics
* [Topic 5: Understanding Agile in Jira](#Understanding-Agile-in-Jira)
* [Topic 13: Using the Backlog](# Using-the-Backlog)
* [Topic 14: Setting Up a Scrum Project](#Setting-Up-a-Scrum-Project)
* [Topic 19: Generating Reports](#Generating-Reports)

---
**Topic Type:** Task  
**Difficulty:** Medium  
**Estimated Time:** 3 to 4 minutes
