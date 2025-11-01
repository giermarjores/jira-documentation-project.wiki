# Workflow Functions Reference

## Purpose
Use this reference when you need to customize Jira workflows with conditions, validators, and post functions. These functions control who can transition issues, whether transitions are valid, and what happens after transitions. This guide helps you choose the right function, configure it, and understand execution order.
By consulting this reference, administrators and project teams can align workflow behavior with organizational policies, improve consistency across projects, and reduce manual errors. It also provides a foundation for scaling processes as teams grow, ensuring that workflows remain both efficient and adaptable to changing requirements.


<img width="418" height="386" alt="Function Configuration" src="https://github.com/user-attachments/assets/8385facc-95a1-40dd-a2fc-7340aa208694" />


## Quick Reference Table

<img width="521" height="288" alt="reference table" src="https://github.com/user-attachments/assets/bff1f2e3-a09a-4aed-ad91-94ea1d92ae19" />


## Detailed Information

### Conditions (When can transition happen?)
Conditions determine who can see or use a transition. If the condition fails, the transition button is hidden.
- User is in role
- Description: Transition available only if user belongs to a project role.
- Use Case: Allow only “Developers” to start work.
- Configuration Example: Add condition → Select Project Role → Choose Developers.
- Condition configuration screenshot
- User is assignee/reporter
- Description: Transition available only to the issue’s assignee or reporter.
- Use Case: Let reporters close their own issues.
- Configuration Example: Add condition → Select Only Assignee.
- Field has value
- Description: Transition available only if a field is populated.
- Use Case: Require “Priority” before moving to “In Progress.”
- Permission check
- Description: Transition available only if user has a specific permission.
- Use Case: Restrict “Approve” transition to users with “Transition Issues” permission.

### Validators (Is transition allowed?)
Validators run after the transition is triggered but before it completes. If validation fails, the transition is blocked with an error message.
- Field required
- Description: Ensures a field is filled before transition.
- Use Case: Require “Resolution” before closing an issue.
- Configuration Example: Add validator → Select Field Required → Choose Resolution.
- Validator configuration screenshot
- User permission validator
- Description: Checks if user has a specific permission.
- Use Case: Ensure only users with “Close Issues” permission can close.
- Parent status validator
- Description: Ensures parent issue is in a specific status.
- Use Case: Prevent subtask closure until parent is “In Progress.”

### Post Functions (What happens after transition?)
Post functions run after a transition completes. They execute in a defined order:
- Create change history
- Update issue status
- Execute custom post functions
- Fire events
- Assign to current user
- Description: Assigns issue to the user performing the transition.
- Use Case: When moving to “In Progress,” assign to developer.
- Post function screenshot
- Update field value
- Description: Automatically sets a field value.
- Use Case: Set “Resolution = Fixed” when closing.
- Add comment
- Description: Adds a predefined comment.
- Use Case: Add “Issue closed by workflow rule.”
- Create subtask
- Description: Creates a subtask automatically.
- Use Case: Generate QA subtask when moving to “Ready for Test.”
- Send notification
- Description: Sends email to selected recipients.
- Use Case: Notify stakeholders when issue is resolved.
- Fire event
- Description: Triggers Jira events for listeners or automation.
- Use Case: Fire “Issue Closed” event for reporting tools.

## Company-Managed vs Team-Managed Differences
* **Company-managed projects**: Full access to all workflow functions, including advanced validators, conditions, and post functions. Ideal for complex workflows that require granular control and centralized administration.
* **Team-managed projects**: Simplified workflow configuration designed for ease of use. You can create and edit workflows directly from the board, but advanced functions like custom validators and post functions are not available. Best suited for autonomous teams that prioritize flexibility over administrative complexity.

## Examples

### Example 1: Restricting Transition to Developers
- Goal: Only developers can move issues to “In Progress.”
- Solution: Add User is in role condition with Developers.

### Example 2: Ensuring Resolution Before Closing
- Goal: Prevent closure without a resolution.
- Solution: Add Field required validator for Resolution.

### Example 3: Auto-Assign on Start Work
- Goal: Assign issue to user who starts work.
- Solution: Add Assign to current user post function on “Start Progress.”
