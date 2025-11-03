# How to Use the Board View in Jira Cloud

## Overview
The **board view** in Jira Cloud gives you a visual workspace where you can track and manage issues as they move through your team’s workflow. 

You can:
- **See work at a glance**: Columns show workflow statuses, so you always know what’s in progress, what’s blocked, and what’s done.
- **Update issue status quickly**: Drag and drop issues between columns to reflect real-time progress.
- **Filter and focus**: Use quick filters and search to zero in on specific issues, assignees, or priorities.
- **Organize with swimlanes**: Group issues by assignee, epic, or queries to highlight related work streams.
- **Adapt to your team’s method**: Scrum boards help you manage sprints, while Kanban boards emphasize continuous flow.

## Prerequisites
* An existing Jira project with a board (Scrum or Kanban).
* Access permissions to view and interact with the board.
* Basic familiarity with Jira issues and workflows

## Time Estimate
5-10 minutes

## Steps

### Access the Board
1. From the Jira sidebar, select **Boards**.
2. Choose your project’s board (Scrum or Kanban).

<img width="525" height="283" alt="Access the Board" src="https://github.com/user-attachments/assets/e99ff9e7-5bec-4fd2-878a-dd095b97cd27" />


### View Board Columns
Board columns display issues grouped by their current workflow status, giving you a clear view of where each issue stands.
* Columns map to workflow statuses.
* Scrum boards typically show: **To Do → In Progress → Done**.
* Kanban boards may include: **Backlog → Selected for Development → In Progress → Done.**
* Each column shows issues currently in that status.

### Move Issues Between Columns
1. Click and hold an issue card.
2. Drag it to the target column.
3. Release to update its workflow status.

<img width="639" height="169" alt="Move Issues" src="https://github.com/user-attachments/assets/52d6aef0-9a88-4e28-9306-a4e02cccce6a" />


### Filter and Search on the Board (if enabled)
* Use the **Quick Filters** at the top to narrow by assignee, priority, or custom filters.
* Use the **Search bar** to find issues by keyword or issue key.

<img width="599" height="416" alt="Use Filter and Search Bar" src="https://github.com/user-attachments/assets/b6aa6fce-d608-4bfd-a4d7-6450348139b9" />

### Use Swimlanes 
A swimlane groups issues into horizontal rows on a board so you can quickly organize and track related work streams.

1. In the board view, click on three dots on upper right and **Configure board**.

<img width="300" height="224" alt="Swimlanes Setting 1" src="https://github.com/user-attachments/assets/76946312-cff8-45dc-aed7-5fc060e13258" />

2. Navigate to the **Swimlanes** menu and set Base Swimlanes on to **Epic**.

**Note**: Swimlanes are not available in certain cases, for example when you are working in a team‑managed project, when you lack board administrator permissions, or when the board is configured with “No swimlanes.”

## Expected Result
You can view your team’s work in a clear, visual format, move issues through workflow stages, and filter or group them for better focus.

## Troubleshooting

**Problem:** You cannot drag issues between columns.

**Solution:** Check if workflow transitions exist between those statuses. Ask your project admin to adjust workflow mappings.

**Problem:** Filters hide too many issues.

**Solution:**  Clear filters or adjust JQL to broaden results.

## Tips for Efficient Use
* Use **keyboard shortcuts** (/ to search, q for quick filters).
* Keep columns aligned with your actual workflow to avoid confusion.
* Limit work in progress (WIP) on Kanban boards to maintain flow.
* Regularly review swimlanes to ensure priorities are visible.

## Next Steps
* Configure board settings for custom workflows.
* Explore backlog management for Scrum boards.

## Related Topics
* [Topic 5: Understanding Agile in Jira](#Understanding-Agile-in-Jira)
* [Topic 11: Transitioning Issues Through Workflow](#Transitioning-Issues-Through-Workflow)
* [Topic 16: Configuring Board Settings](#Configuring-Board-Settings)

---
**Topic Type:** Task  
**Difficulty:** Easy  
**Estimated Time:** 1.5 hours
