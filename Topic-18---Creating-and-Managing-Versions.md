# How to Create and Manage Versions in Jira

## Overview
This task shows you how to create, manage, and release versions in Jira to track software features and bug fixes across releases.

## Prerequisites
* Access to a Jira Software project
* Project Administrator permission
* Familiarity with issues and boards

## Time Estimate
10-15 minutes

## What Are Versions and Releases?
- Versions (also called releases) represent milestones in your project.
- Use versions to group issues that will be delivered together.
- Versions help you plan, track, and communicate software delivery.
- Use them when you want to organize work by release date or feature set.

## Version Status Explained
Each version has a status that reflects its lifecycle:
- **Unreleased**: You’ve created the version, but haven’t released it yet.
- **Released**: You’ve marked the version as complete and delivered.
- **Archived**: You’ve hidden the version from active views. Use this to clean up old releases.

## Steps

### Step 1: Open the Versions Page
* Go to your project.
* Select Project settings > Versions (sometimes labeled Releases).

<img width="509" height="176" alt="Open version" src="https://github.com/user-attachments/assets/4bfe5e7f-ba84-4993-82cd-4badd8f2823b" />

### Step 2: Create a Version
1. On the Versions page, click Create version.
2. Enter a name (e.g., v1.0), optional description, and start/release dates.
3. Click Save.

<img width="231" height="321" alt="Create version" src="https://github.com/user-attachments/assets/982fe04d-27d6-454f-bce1-c42771257002" />


### Step 3: Assign Issues to a Version
1. Open an issue.
2. In the Fix version field, select the version you created.
3. Save the issue.


<img width="394" height="148" alt="Assign issues" src="https://github.com/user-attachments/assets/1ced1ddc-cca4-4f0c-bf24-11e3a7aaf062" />

### Step 4: Release a Version
1. Return to the Versions page.
2. Select the version and click Release.
3. Confirm the release date and click Release.

<img width="308" height="260" alt="Release" src="https://github.com/user-attachments/assets/63d42ab5-86c3-4f28-ae14-3a76a119c89b" />

### Step 5: Track Progress with Reports
1. From the Versions page, select a version.
2. View the Version Report to see completed vs. remaining issues.

<img width="539" height="356" alt="Version Report" src="https://github.com/user-attachments/assets/604cdcd5-d642-462e-b613-e51c29970a68" />

## Expected Result
You can now create versions, assign issues, release them, and track progress. Versions help you organize work for software releases.

Note: Versions differ from sprints.

* Versions represent release milestones.
* Sprints represent short, time-boxed work cycles.

## Troubleshooting

**Problem:** You cannot see the Versions page.

**Solution:** Confirm you have Project Administrator permissions.

**Problem:** Issues do not appear in the Version Report.
  
**Solution:** Ensure issues are assigned to the correct Fix version field.

**Problem:** Release button is disabled.

**Solution:** Check that the version has at least one issue or a set release date.

## Next Steps
* Assign more issues to your version.
* Generate detailed reports for stakeholders.
* Explore permissions to delegate version management.

## Related Topics
- [Topic 2: Key Concepts and Terminology](#Key-Concept-and-Terminology)
- [Topic 19: Generating Reports](#Generating-Reports)
- [Topic 20: Managing Project Permissions](#Managing-Project-Permissions)

---
**Topic Type:** Task  
**Difficulty:** Medium
**Estimated Time:** 2 hours
