# Transitioning Issues Through Workflow

## Overview
Workflows define the lifecycle of an issue in Jira. Transitioning an issue means moving it from one status to another (e.g., from "To Do" to "In Progress"). Understanding how to transition issues is essential for tracking work progress.

## Prerequisites
- Permission to edit issues
- Understanding of your project's workflow

## What is a Workflow Transition?
A **transition** is the movement of an issue from one status to another. Each transition may have:
- **Conditions:** Rules that must be met before the transition is available
- **Validators:** Checks that must pass before the transition completes
- **Post Functions:** Actions that happen automatically after transition (e.g., send notification)

## Common Workflow Statuses
- **To Do:** Work not yet started
- **In Progress:** Work currently being done
- **In Review:** Work awaiting approval
- **Done:** Work completed

## Method 1: Using Transition Buttons (Issue View)

### Steps
1. **Open the Issue** you want to transition
2. **Look for Transition Buttons** in the top-right area of the issue
   - Examples: "Start Progress," "Resolve," "Close"
3. **Click the Appropriate Transition Button**
4. **Fill in Required Fields** (if a transition screen appears)
   - Some transitions require additional information (resolution, comment, etc.)
5. **Click "Transition"** or the button name to complete

### Expected Result
- Issue status changes to the new status
- Issue appears in the corresponding column on the board
- Activity log records the transition

## Method 2: Drag and Drop (Board View)

### Steps
1. **Navigate to Your Board** (Board tab in sidebar)
2. **Find the Issue Card** you want to transition
3. **Click and Hold** the issue card
4. **Drag the Card** to the target column (status)
5. **Release** to drop the card

### Expected Result
- Issue moves to new column
- Status updates automatically
- Faster than using transition buttons

## Handling Transition Screens

Some transitions require you to fill in additional information:

### Common Required Fields
- **Resolution:** Why the issue is being closed (Fixed, Won't Fix, Duplicate, etc.)
- **Comment:** Explanation for the transition
- **Time Spent:** For time tracking
- **Fix Version:** Which release the issue is fixed in

### Steps
1. **Click Transition Button**
2. **Transition Screen Appears**
3. **Fill in Required Fields** (marked with red asterisk *)
4. **Optional Fields** can be left blank
5. **Click Submit**

## Troubleshooting

### Problem: Transition Button Not Visible

**Possible Causes:**
- You don't have permission to perform that transition
- Workflow conditions aren't met (e.g., must be assignee)
- Issue is in a status where that transition isn't available

**Solutions:**
- Check with project admin about permissions
- Verify you meet the conditions (e.g., assign issue to yourself first)
- Review the workflow diagram to see available transitions

### Problem: Can't Complete Transition

**Possible Causes:**
- Required fields not filled in
- Validators failing (e.g., subtasks must be closed first)

**Solutions:**
- Fill in all required fields marked with *
- Resolve any validator errors shown in red
- Check that all subtasks are complete (if required)

### Problem: Issue Doesn't Appear in Expected Column

**Possible Causes:**
- Board column mapping doesn't match workflow status
- Board filter excludes the issue

**Solutions:**
- Check board configuration (Board Settings → Columns)
- Verify issue meets board filter criteria
- Refresh the board

## Best Practices

### 1. Add Meaningful Comments
When transitioning, especially to "Done," add a comment explaining:
- What was accomplished
- Any relevant details for future reference

### 2. Update Related Fields
Before transitioning to "Done":
- Add time spent (if tracking time)
- Set resolution
- Update fix version
- Link to related issues

### 3. Use Keyboard Shortcuts
- Press `.` (period) to quickly access transitions
- Use number keys to select transition

### 4. Transition in Bulk
For multiple issues:
1. Select multiple issues (checkbox on board or list view)
2. Right-click or use bulk actions menu
3. Select "Transition issues"
4. Choose target status

## Workflow Examples

### Standard Software Development Workflow


To Do → In Progress → Code Review → Testing → Done


### Simple Task Workflow


To Do → In Progress → Done


### Bug Workflow


Open → In Progress → Fixed → Testing → Closed ↓ Won't Fix → Closed


## Understanding Workflow Diagrams

Most projects allow you to view the workflow diagram:

### Steps to View Workflow
1. **Go to Project Settings** (gear icon)
2. **Click "Workflows"** (Company-managed projects)
3. **Click "Diagram"** to see visual representation

### Diagram Elements
- **Circles:** Statuses
- **Arrows:** Transitions
- **Labels:** Transition names

## Related Topics
- [[Key Concepts and Terminology]]
- [[Using the Board View]]
- [[Customizing Workflows]]
- [[Workflow Functions Reference]]

## Quick Reference: Common Transitions

| Transition | From Status | To Status | When to Use |
|------------|-------------|-----------|-------------|
| Start Progress | To Do | In Progress | Beginning work |
| Stop Progress | In Progress | To Do | Pausing work |
| Resolve | In Progress | Done | Completing work |
| Reopen | Done | To Do | Work needs revision |
| Close | Done | Closed | Final completion |

