# Troubleshooting Common Issues

## Overview
This topic lists frequent Jira problems, quick diagnostics, and step‑by‑step fixes to restore normal operation.  
Follow the checklist in each section before escalating to project admins or support.

---

## Access and Permissions
| Problem | Quick checks | Fix |
| --- | --- | --- |
| Can't see a project | Confirm you are logged in; check project browser and filters | Request **Browse Projects** permission from project admin |
| Can't create issues | Verify project and issue‑type permissions | Ask admin to grant **Create Issues** for your role or group |
| Restricted actions (edit, transition) | Check role and issue security level | Request appropriate project permissions or role assignment |

---

## Search and Filters
| Problem | Quick checks | Fix |
| --- | --- | --- |
| Search returns no results | Verify global filters, project scope, and JQL syntax | Broaden filters; correct JQL; remove unnecessary clauses |
| Saved filter missing | Check filter owner and sharing settings | Restore share settings or ask owner to re-share the filter |
| Unexpected results in boards | Confirm board filter and sub-filter | Edit board filter to include correct projects/issue types |

---

## Notifications
| Problem | Quick checks | Fix |
| --- | --- | --- |
| Not receiving emails | Check profile notification settings and spam folder | Verify global notification scheme and mail server; ask admin to re-enable |
| Receiving too many emails | Identify watched issues and notification settings | Unwatch issues; adjust personal notification preferences |

---

## Board and Workflow
| Problem | Quick checks | Fix |
| --- | --- | --- |
| Issue won't move on board | Compare issue status vs board column status mapping | Update board mapping or transition issue to an allowed status |
| Can't start sprint | Confirm sprint permissions and backlog readiness | Ensure you have **Manage Sprints** and that sprint has at least one issue; check board filter |

---

## Performance and Attachments
| Problem | Quick checks | Fix |
| --- | --- | --- |
| Slow loading or timeouts | Test network, browser, and other users' access | Clear browser cache, try a different browser, check network; report recurring slowness to admin |
| Attachment upload fails | Check file size, file type, and disk quotas | Compress file, change file type, or ask admin to increase attachment limits |

---

## Troubleshooting Workflow (quick checklist)
1. Reproduce the problem and note exact steps and error messages.  
2. Check your permissions and role for the affected project.  
3. Verify filters, board settings, and workflow mappings.  
4. Clear browser cache and retry in an incognito window.  
5. Document findings and escalate to the project admin or support with screenshots and steps to reproduce.

---

## Tips
- Always check permissions before making configuration changes.  
- Test changes in a sandbox or test project when possible.  
- Keep screenshots, exact timestamps, and user IDs when escalating.  
- Use concise, action‑focused language when reporting issues.

---

## Related Topics
- [[Managing Project Permissions]]  
- [[Managing Notifications]]  
- [[Testing Workflows in a Sandbox]]

**Last Updated:** October 2025  
**Reading Time:** ~3 minutes  
**Difficulty Level:** Intermediate
