## Table of Contents

1. [Development](#development)

- [User Stories Completed](#user-stories-completed)
- [Team Activity](#team-activity)

2. [Technology Use](#technology-use)

- [Design](#design)
- [Code Quality](#code-quality)
- [Testing](#testing)
- [Deployment](#deployment)

3. [Scrum Process](#scrum)

## Development

<details>
<summary>click to expand</summary>

### User Stories Completed

[User story one (Bar Graph)](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/58 "Contamiant Bar Graph")

Related tickets:

- [Ticket 1](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/63 "Display Bar Graph for Average Contaminant Limit Levels")
- [Ticket 2](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/62 "Display Bar Graph for Average Contaminant Maximums")
- [Ticket 3](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/61 "Display Bar Graph for Average Contaminant Minimums")
- [Ticket 4](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/60 "Add Frontend Graphing Library to Project")
- [Ticket 5](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/59 "Research Frontend Graphing Library")

[User story two (Stream Popups)](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/47 "Interactive Stream Monitoring Station Icons")

Related tickets:

- [Ticket 1](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/67 "Modify Frontend To Display Stream Icons")
- [Ticket 2](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/68 "Modify Frontend to Display Stream Icon Popups")
- [Ticket 3](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/66 "Add SpringBoot Endpoints for Stream Parameter Results")
- [Ticket 4](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/65 "Add Database Table for Average Stream Parameter Results")

[Deployment Server](https://aquametric.socs.uoguelph.ca/)

For user story one, the bar graphs are visible by scrolling down the main page, below the map.For user story two, scroll down to the map. Allow the map to load fully, and then observe the blue icons on the map. The majority of these icons are stream icons. Click on one, and a popup will appear. On this popup will be stream information (identifiable by a station ID).

### Team Activity

- [End of Semester Milestone Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/milestones/2#tab-issues)
- [Group productivity analytics dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/analytics/productivity_analytics?group_id=cis3760f24%2Faquametric&project_id=cis3760f24%2Faquametric%2Fwaterwize&merged_after=2024-10-09T00%3A00%3A00Z&merged_before=2024-11-08T23%3A59%3A59Z)
- [Group contribution analytics dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/contribution_analytics)

</details>

## Technology Use

<details>
<summary>Click to expand</summary>

### Design

[Design wiki page](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Design)

### Code Quality

Analyse the technical debt here and put links to the sonarqube projects. Remember to include links to the related tech tasks inline in your analysis.

[SonarQube backend](https://sonarqube.socs.uoguelph.ca/dashboard?id=aquametric_backend) [SonarQube frontend](https://sonarqube.socs.uoguelph.ca/dashboard?id=aquametric_frontend) [SonarQube fetcher](https://sonarqube.socs.uoguelph.ca/dashboard?id=aquametric_fetcher)

During this sprint, the following tech tasks, representing SonarQube analysis, were fixed:

- [Task 1](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/55 "Fetcher: Merge multiple RUN instructions into 1 RUN instruction")
- [Task 2](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/52 "Frontend: Remove/Merge redundant import statements")
- [Task 3](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/50 "Frontend: Rename “Map” function with a different name")
- [Task 4](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/56 "Fetcher: Remove cache after installing packages in Dockerfile")
- [Task 5](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/53 "Backend: Remove unused imports from backend code")
- [Task 6](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/49 "Frontend: Replace array indices for React element keys with unique IDs")
- [Task 7](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/48 "Frontend: Replace interactive div element with a native interactive element")
- [Task 8](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/57 "Fetcher: Replace shell form CMD instruction with exec form CMD instruction")
- [Task 9](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/51 "Frontend: Ensure consistent naming for useState getter and setter pairs")
- [Task 10](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/54 "Fetcher: Specify exception class to catch or reraise exceptions")

This represented the majority of the issues reported by SonarQube (prior to the work completed over this sprint).

### Testing

[Testing wiki page](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Testing)

[Integration test execution \[1\]](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Integration-Test-Execution-1)

Integration test execution \[2\]:

[System Acceptance test execute \[1\]](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Acceptance-Test-Execution-1)

[System Acceptance test execute \[2\]](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Acceptance-Test-Execution-2)

### Deployment

[See here.](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Deployment-Instructions)

## Scrum

<details>
<summary>Click to expand</summary>

[User story one (Bar Graph)](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/58 "Contamiant Bar Graph")

Related tickets:

- [Ticket 1](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/63 "Display Bar Graph for Average Contaminant Limit Levels")
- [Ticket 2](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/62 "Display Bar Graph for Average Contaminant Maximums")
- [Ticket 3](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/61 "Display Bar Graph for Average Contaminant Minimums")
- [Ticket 4](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/60 "Add Frontend Graphing Library to Project")
- [Ticket 5](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/59 "Research Frontend Graphing Library")

[User story two (Stream Popups)](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/47 "Interactive Stream Monitoring Station Icons")

Related tickets:

- [Ticket 1](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/67 "Modify Frontend To Display Stream Icons")
- [Ticket 2](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/68 "Modify Frontend to Display Stream Icon Popups")
- [Ticket 3](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/66 "Add SpringBoot Endpoints for Stream Parameter Results")
- [Ticket 4](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/65 "Add Database Table for Average Stream Parameter Results")

[Sprint 8 issue-board](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1309?iteration_id=706)

[Tech Task issue-board](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1285?label_name%5B%5D=Technical+Debt)

[Product Backlog Board](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1050)

[Sprint 8 meeting documentation](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Scrum-Meetings#sprint-8)

</details>

</details>

