# ProjectPulse AI – Five Developer Dataset

This is SYNTHETIC but realistic demo data. It is not real employee or company data.

## Files
- jira_issues_import.csv: 100 issues across four software projects, suitable as a starting point for Jira CSV import.
- developers.csv: five synthetic developers, roles, skills and weekly capacity.
- projects.csv: four project records.
- issue_links.csv: illustrative blocked-by dependencies.
- weekly_capacity.csv: four weekly workload/capacity snapshots.
- issues.jsonl: issue records for Python, SQLite or analytics ingestion.

## Scenarios
Five developers across multiple projects; uneven workloads; different capacity; overdue open tasks; future due dates; To Do, In Progress, In Review, Blocked and Done; priority levels; unassigned work; estimates; story points; sprints; components; labels; issue dependencies; completed issues and resolution dates.

## Jira import cautions
- Synthetic example.test emails and developer names are not Jira accounts. Replace Assignee with real Jira users or import issues unassigned.
- Map statuses to statuses available in your Jira workflow.
- Story Points, Sprint, Component, estimates and source IDs may require Jira fields and import mappings.
- Test 10–20 records in a test project before importing all 100.
- This data is for software testing and portfolio demonstration, not actual staffing/performance decisions.

## Workload calculations
Open remaining effort = sum Remaining Estimate (hours) for assigned issues whose status is not Done.
Weekly utilisation = Planned workload / Weekly capacity * 100.
Suggested flags: >110% overloaded; 85–110% balanced; <85% under-utilised.
Do not judge performance using issue counts alone. Consider effort, availability, complexity, dependencies and time period.

## Suggested AI questions
- Which developer is overloaded this week?
- Show each developer's open remaining effort.
- Which developers have overdue issues?
- Which blocked issues threaten delivery?
- Who is assigned to the most projects?
- Show workload by project and developer.
- Which high-priority issues are overdue?
