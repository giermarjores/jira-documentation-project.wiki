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
10–15 minutes.

## Steps

### Step 1: Access Advanced Search
1. Click the **Search** bar at the top of Jira.
2. Select **Advanced issue search**.
3. Switch to JQL mode by clicking **Switch to JQL**.

<img width="738" height="147" alt="Access Advanced Search2" src="https://github.com/user-attachments/assets/ff421c1c-7a44-48ba-9cfd-fbdd152889ba" />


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

<img width="672" height="265" alt="Enter a Basic Query" src="https://github.com/user-attachments/assets/90be33cd-5609-44b3-bfc9-0d35da1bc6ba" />

Refer to Topic 26: JQL Quick Reference Guide for more syntax options.

### Step 3: Save Your Filter
1. Click **Save as** above the results.
2. Enter a filter name and click **Submit**.

<img width="515" height="303" alt="Save Your Filter" src="https://github.com/user-attachments/assets/765a0313-c25d-414d-bb7b-f00bfdf594c2" />


### Step 4: Subscribe to Filter (Optional)
1. Go to **Filters > View all filters**.
2. Find your saved filter and click the ... menu.
3. Select **Manage subscriptions**.

<img width="523" height="355" alt="Subscribe" src="https://github.com/user-attachments/assets/152c7eb6-119a-4d87-bf5a-390096bb6e69" />


## Expected Result
You can now run saved filters anytime, share them with your team, or set up email subscriptions for updates.

## JQL Syntax Basics

<img width="548" height="224" alt="JQL Syntax Basics" src="https://github.com/user-attachments/assets/d75dd5fd-6921-448e-9225-e1f254e8e10e" />

Need more help? You can download the [JQL Cheat Sheet here](https://atlassianblog.wpengine.com/wp-content/uploads/2022/03/atlassian-jql-cheat-sheet-2.pdf)!

## Troubleshooting

**Problem:** Syntax error when entering query

**Solution:** Check for missing quotes, parentheses, or unsupported fields. Use the autocomplete suggestions.

**Problem:** No results returned

**Solution:** Try simplifying the query or checking project permissions.

## Next Steps
- Try combining filters with dashboards
- Explore more advanced JQL functions

## Related Topics
* [Topic 8: Searching for Issues](#Searching-for-Issues)
* [Topic 26: JQL Quick Reference Guide](#JQL-Quick-Reference-Guide)

---
**Topic Type:** Task  
**Difficulty:** Medium  
**Estimated Time:** 10-15 minutes
