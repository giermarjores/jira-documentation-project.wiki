# Customizing Workflows

## Overview
Workflows define the sequence of statuses and transitions an issue follows from creation to completion.  
Customizing workflows in Jira lets you align the issue lifecycle with your team’s process, enforce rules, and automate routine actions.

---

## Prerequisites
| Requirement | Description |
| --- | --- |
| Permissions | Jira Administrator or Project Administrator permissions. |
| Process definition | A documented, agreed-upon description of your team’s steps and exit criteria. |

---

## Procedure
| Step | Action | Notes |
| --- | --- | --- |
| 1 | Open the project and go to **Project settings** | Navigate to the project you will modify. |
| 2 | Click **Workflows** | Displays workflows associated with the project. |
| 3 | Select the workflow to edit | Choose the active or draft workflow you will update. |
| 4 | Click **Edit** | Opens the workflow editor (diagram or text mode). |
| 5 | Add statuses | Click **Add status**; enter a name and choose a category (To Do, In Progress, Done). |
| 6 | Add or modify transitions | Drag or create arrows between statuses; give transitions clear, action-oriented names (e.g., Start Progress, Resolve). |
| 7 | Configure rules (optional) | Add **Conditions**, **Validators**, and **Post functions** to enforce business logic and automate actions. |
| 8 | Save and publish | Save your changes and publish the workflow to apply them to the project. |

---

## Expected Result
| Outcome | Description |
| --- | --- |
| Workflow updated | Diagram and status list reflect the team’s process. |
| Controlled transitions | Conditions and validators restrict who can perform transitions and when. |
| Automated actions | Post functions apply updates (e.g., set fields, add comments) automatically. |

---

## Best Practices
- Start simple: implement core steps first, then iterate.  
- Use concise, action-oriented names for statuses and transitions.  
- Limit statuses to reduce complexity and make the board readable.  
- Test changes in a sandbox or draft workflow before publishing to production.  
- Document each status and transition, including entry/exit criteria.  
- Apply Conditions and Validators sparingly to avoid blocking legitimate work.  

---

## Related Topics
- [[Transitioning Issues Through Workflow]]  
- [[Workflow Functions Reference]]  
- [[Testing Workflows in a Sandbox]]

**Last Updated:** October 2025  
**Reading Time:** ~4 minutes  
**Difficulty Level:** Intermediate
