# How to Configure Work Types and Screens in Jira

## Overview
**Configuring Work Types and Screens** in Jira lets you decide what kinds of works your project will track and which fields appear when users create, edit, or view them. In company‑managed projects, this setup ensures consistency across teams, reduces clutter, and helps capture the right information at the right time. It also provides administrators with flexibility to align Jira with organizational standards, support reporting requirements, and create a smoother user experience by showing only the most relevant fields for each work type and action.

## Prerequisites
* You must be a Project Administrator or Jira Administrator.
* Familiarity with Jira Cloud navigation.
* Access to the Project Settings menu.

## Time Estimate
20-30 minutes

## Steps

### Step 1: Understand the Relationship Between Work Types and Screens
Before configuring, you need to understand the hierarchy:
* Work Type → defines the kind of work (e.g., Bug, Task, Epic).
* Work Type Scheme → groups work types available in a project.
* Screen Scheme → maps actions (Create, Edit, View) to screens.
* Screens → define which fields appear during those actions.
This relationship ensures that the right fields appear for the right work types.

### Step 2: Create a Custom Issue Type
1. Go to Jira **Settings** > **Work types**.
2. Select **Work types**.
3. Click Add Work type.

<img width="713" height="308" alt="Add work type" src="https://github.com/user-attachments/assets/7a670aae-3fe4-45f1-b163-4730a2e94ec5" />

1. Enter a **Name** (e.g., “Customer Request”) and **Description**.
2. Select a **Work type scheme**.
3. Choose Standard Work Type or Sub-task.
4. Click on **Add**.

<img width="452" height="364" alt="Add work type field" src="https://github.com/user-attachments/assets/abee8e1e-d7c8-4492-855e-a583d696dccc" />

### Step 3: Configure an Work Type Scheme
1. In Jira **Settings** > **Work types**, select **Work Type Schemes**.
2. Choose an existing scheme or create a new one.
3. Add your custom issue type to the scheme.
4. Associate the scheme with your project.

<img width="684" height="446" alt="Add issue type scheme" src="https://github.com/user-attachments/assets/9c5ba62b-f1c1-4457-8ace-c0fb8bc98595" />


### Step 4: Edit Screens (Create, Edit, View)
1. Go to Jira Settings > **Work Items** > **Screens**.
2. Select an existing screen or create a new one.
3. Add or remove fields as needed.
Example: Add Customer Priority to the Create screen.

<img width="701" height="392" alt="Add or remove fields" src="https://github.com/user-attachments/assets/73e30de6-14ac-4a28-a90e-35f303ac63bf" />


### Step 5: Configure Field Tabs
1. Go to Jira **Settings** > ****Work Items**** > **Field configurations**.
2. Select an existing field configuration or create a new one.
3. Turn the **Required** toggle switch on or off for each field, depending on your preference.

<img width="709" height="284" alt="Field configuration" src="https://github.com/user-attachments/assets/3518b94c-b324-4a33-b896-3396d9e185f0" />


### Step 6: Associate Screens with Issue Types
In Jira **Settings** > **Work items**, select **Screen schemes**.
1. Click Edit in the row of the Work item Operation you want to edit.

<img width="704" height="329" alt="Edit Screen Scheme" src="https://github.com/user-attachments/assets/6db0d36e-32ea-44b4-bf69-8cc3905c07dd" />

2. Select the screen that you want to use as default work item operation.


<img width="464" height="185" alt="Select screen" src="https://github.com/user-attachments/assets/9415cca1-e46d-4fa0-bf1d-914288b65f9d" />



## Expected Result
* Your project now includes a custom issue type.
* The issue type is part of an issue type scheme.
* Each action (Create, Edit, View) uses the correct screen.
* Fields appear only where they are relevant.

## Troubleshooting

**Problem:** Custom issue type does not appear in the project.  

**Solution:** Verify that the issue type is added to the project’s issue type scheme.


**Problem:** Fields are missing when creating or editing an issue. 

**Solution:** Check that the field is added to the correct screen and that the screen is mapped in the screen scheme.


**Problem:** Fields appear but are not editable.  

**Solution:** Confirm field context and permissions in Field Configurations.


**Problem:** A field is visible on one action (e.g., Create) but not on another (e.g., Edit).

**Solution:** Remember that each action uses its own screen. Add the field to all relevant screens in the screen scheme.


**Problem:** Changes to screens are not reflected immediately.

**Solution:** Clear your browser cache or refresh the issue page. In some cases, Jira requires a page reload to display updated fields.


**Problem:** Workflow transitions show unexpected fields.

**Solution:** Check if a transition screen is configured in the workflow. Transition screens override the default screen scheme for that action.


**Problem:** Users report inconsistent field visibility across projects.

**Solution:** Confirm that the same issue type scheme and screen scheme are applied consistently. Company‑managed projects allow different configurations, so alignment must be intentional.


## Configuration Best Practices
* **Keep screens focused**: Only include fields that users truly need. Too many fields slow down adoption and reduce data quality.
* **Use tabs strategically**: Group related fields (e.g., “Details,” “Tracking”) so users can find information quickly.
* **Document your design**: Record why each custom issue type or field exists. This avoids confusion when onboarding new team members.
* **Test before rollout**: Apply changes in a sandbox or test project first. Confirm that workflows, permissions, and reports still function as expected.
* **Review regularly**: Schedule audits of issue types, schemes, and screens. Remove unused fields or types to keep the system lean.
* **Align with reporting needs**: Ensure required fields for dashboards or compliance reports are always visible on the correct screens.
* **Balance flexibility and control**: Allow customization where it helps teams, but maintain standards across projects to avoid fragmentation.
* **Communicate changes**: Let users know when new fields or issue types are introduced, and provide short usage guidelines.

## Next Steps
* Configure Custom Fields.
* Review Field Types Reference.
* Explore Key Concepts and Terminology.

## Related Topics
- [Topic 2: Key Concepts and Terminology](#Key-Concept-and-Terminology)
- [Topic 22: Creating Custom Fields](#Creating-Custom-Fields)
- [Topic 28: Field Types Reference](#Field-Types-Reference)

---
**Topic Type:** Task  
**Difficulty:** Hard  
**Estimated Time:** 20-30 minutes
