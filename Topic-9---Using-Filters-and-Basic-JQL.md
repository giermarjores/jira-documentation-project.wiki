# How to Use Filters and Basic JQL

## Overview
### What is JQL?
**Jira Query Language (JQL)** is a specialized search syntax used in Jira to locate issues based on specific criteria such as assignee, status, priority, and creation date. It allows for more precise and flexible searches than the basic search interface.

### What can you do with JQL?
With JQL, you can build tailored queries to surface exactly the issues you need. You can turn these queries into reusable filters, share them with your team, and even set up subscriptions for regular updates. Whether you're tracking your own tasks, monitoring recent activity, or identifying unassigned high-priority items, JQL gives you full control over how you search.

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
* reporter = currentUser() — shows issues reported by the currently logged-in user
* due <= endOfDay() — shows issues that are due today
* status changed TO "Done" AFTER -5d — shows issues marked as Done within the last 5 days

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

## JQL Syntax Basics

<img width="365" height="149" alt="JQL Syntax Basics" src="https://github.com/user-attachments/assets/d75dd5fd-6921-448e-9225-e1f254e8e10e" />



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
**Difficulty:** [Hard]  
**Estimated Time:** 2 minutes
