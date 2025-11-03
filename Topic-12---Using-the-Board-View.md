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

### Understand Board Columns
* Columns map to workflow statuses.
* Scrum boards typically show: **To Do → In Progress → Done**.
* Kanban boards may include: **Backlog → Selected for Development → In Progress → Done.**
* Each column shows issues currently in that status.

### Move Issues Between Columns
1. Click and hold an issue card.
2. Drag it to the target column.
3. Release to update its workflow status.

### Filter and Search on the Board
* Use the **Quick Filters** at the top to narrow by assignee, priority, or custom filters.
* Use the **Search bar** to find issues by keyword or issue key.

### Use Swimlanes (if enabled)
* Swimlanes divide the board into horizontal rows.
* Common swimlane types: **by Assignee, by Epic, by Queries (JQL)**.
* They help you group and track related work streams.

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
* Topic 5: Understanding Agile in Jira(#Understanding-Agile-in-Jira)
* Topic 11: Transitioning Issues Through Workflow(#Transitioning-Issues-Through-Workflow)
* Topic 16: Configuring Board Settings(#Configuring-Board-Settings)

---
**Topic Type:** Task  
**Difficulty:** [Easy]  
**Estimated Time:** 1.5 hours
