# JQL Quick Reference Guide

## Overview
JQL (Jira Query Language) allows advanced searching and filtering of issues.

## Common Fields
- `assignee`
- `reporter`
- `status`
- `priority`
- `project`
- `labels`
- `created`
- `updated`

## Operators
- `=`, `!=`, `<`, `>`, `>=`, `<=`
- `IN`, `NOT IN`
- `~` (contains)
- `!~` (does not contain)

## Keywords
- `AND`, `OR`, `NOT`
- `ORDER BY`

## Functions
- `currentUser()`
- `startOfDay()`, `startOfWeek()`
- `endOfDay()`, `endOfWeek()`
- `now()`

## Example Queries
- `assignee = currentUser() AND status != Done`
- `project = WEB AND priority = High`
- `created >= -7d ORDER BY created DESC`
- `status IN ("To Do", "In Progress") AND labels = release1`

## Tips
- Use quotes for multi-word values
- Save queries as filters for quick access

## Related Topics
- [[Using Filters and Basic JQL]]
- [[Searching for Issues]]

