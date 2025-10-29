# How to Use Filters and Basic JQL

## Overview
Using Jira Query Language (JQL), you can search issues with custom queries, organize results into filters, and save those filters for repeated use. JQL helps you find exactly what you need—whether it's issues assigned to you, tasks created this week, or high-priority items with no assignee.

## Prerequisites
- You have access to a Jira project
- You understand basic Jira navigation
- You have permission to view and save filters

## Time Estimate
10–15 minutes

## Steps

### Step 1: Access Advanced Search
1. Click the **Search** bar at the top of Jira.
2. Select **Advanced issue search**.
3. Switch to JQL mode by clicking **Switch to JQL**.


**What you see:**
- Search issues panel
- JQL input field

### Step 2: Enter a Basic JQL Query
Try this example to find issues assigned to you:
assignee = currentUser()

Other useful examples:
* project = "PROJ" AND status = "In Progress" — shows active issues in a specific project
* created >= -7d — shows issues created in the last 7 days
* priority = High AND assignee is EMPTY — shows unassigned high-priority issues

Refer to Topic 26: JQL Quick Reference Guide for more syntax options.

### Step 3: Save Your Filter
1. Click **Save as** above the results.
2. Enter a filter name and click **Submit**.

### Step 4: Subscribe to Filter (Optional)
1. Go to **Filters > View all filters**.
2. Find your saved filter and click the ... menu.
3. Select **Manage subscriptions**.

## Expected Result
You can now run saved filters anytime, share them with your team, or set up email subscriptions for updates.

## Troubleshooting

**Problem:** Syntax error when entering query

**Solution:** Check for missing quotes, parentheses, or unsupported fields. Use the autocomplete suggestions.

**Problem:** No results returned

**Solution:** Try simplifying the query or checking project permissions.

## Next Steps
- Try combining filters with dashboards
- Explore more advanced JQL functions

## Related Topics
* Topic 8: Searching for Issues
* Topic 26: JQL Quick Reference Guide

---
**Topic Type:** Task  
**Difficulty:** [Easy/Medium/Hard]  
**Estimated Time:** [X] minutes
