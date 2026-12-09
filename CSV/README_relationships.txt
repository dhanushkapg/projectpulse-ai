ProjectPulse related CSVs – based on Jira(3).csv
=================================================

IMPORTANT:
- The parent jira_issues table is to be populated from the user's Jira API export / Jira.csv.
- The column `Issue id` in that parent table is the Jira issue ID and is the common foreign key used by issue_assignments.csv, issue_estimates.csv and issue_components.csv.
- Jira issue IDs in this export are unique (100 rows, 100 distinct IDs).
- `project_id`, `sprint_id`, and `component_id` are locally generated ProjectPulse dimension keys, NOT Jira IDs.
- `developers.developer_id` uses `Custom field (Assignee ID)` from the source export.
- Eight issues have no custom assignee ID; their `developer_id` in issue_assignments.csv is blank.
- `projects.workstream_name` comes from `Custom field (Project name)`. The standard Jira `Project name` field in this export is "Dev"; therefore both the custom workstream name and standard Jira project name/key are retained to avoid conflating them.
- Sprint start/end dates and goals were not provided and are blank.
- Developer capacity is intentionally blank. No 60-hour or other assumed capacity has been invented.
- Developer workload is calculated from assigned issue estimates grouped by developer and sprint.
- Worklog actual hours are not created because the source export does not contain individual worklog records.
- These are supporting/dimension and derived CSVs, not a replacement for the Jira API issue source.

Suggested relationships:
1. jira_issues."Issue id" (PK) -> issue_assignments.issue_id (FK)
2. jira_issues."Issue id" (PK) -> issue_estimates.issue_id (FK)
3. jira_issues."Issue id" (PK) -> issue_components.issue_id (FK)
4. developers.developer_id (PK) -> issue_assignments.developer_id (FK, nullable for unassigned)
5. projects.project_id (PK) -> issue_assignments.project_id (FK)
6. sprints.sprint_id (PK) -> issue_assignments.sprint_id (FK)
7. components.component_id (PK) -> issue_components.component_id (FK)
8. developers.developer_id + sprints.sprint_id -> developer_capacity and developer_workload

Load order:
developers, projects, sprints, components, jira_issues, issue_assignments, issue_estimates, issue_components, developer_capacity, developer_workload, project_summary.
