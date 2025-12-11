## Table of Contents

1. [Development](#development)

- [User Stories Completed](#user-stories-completed)
- [Team Activity](#team-activity)
- [Sprint Specific Development Requirements](#sprint-specific-development-requirements)

2. [Technology Use](#technology-use)
3. [Scrum Process](#scrum)

## Development

<details>
<summary>click to expand</summary>

### User Stories Completed

1. Note status ( yatdl#23)
2. Filter tasks ( yatdl#24)

The application can be viewed [here](https://aquametric.socs.uoguelph.ca/). The status of a new note can be modified through the "Select status" button below the text box. Once a note is added, it will display in the column associated with its status. A user is able to change the status of a note by clicking on the "Edit" button below it. If they choose to modify a status, the note is automatically filtered into the correct column.

### Team Activity

- Link to the burndown chart for the current milestone: [Burndown Chart](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/milestones/1#tab-issues)
- Link to the group productivity analytics dashboard: [Group Productivity Analytics](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/analytics/productivity_analytics?group_id=cis3760f24%2Faquametric&project_id=cis3760f24%2Faquametric%2Fyatdl&merged_after=2024-08-19T00%3A00%3A00Z&merged_before=2024-09-18T23%3A59%3A59Z)
- Link to the group contribution analytics dashboard: [Group Contribution Analytics](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/contribution_analytics)

</details>

## Technology Use

<details>
<summary>Click to expand</summary>

1. Frontend Unit Testing ( yatdl#32)
2. Backend Unit Testing ( yatdl#33)

The frontend unit testing was done using the [React testing library](https://testing-library.com/docs/react-testing-library/intro/), along with [Jest](https://jestjs.io/) as a mocking framework. Tests can be run in the frontend Docker container by running `npm test`. For more info [click here](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Frontend-Testing-Documentation). 

The backend unit testing was done using [JUnit](https://junit.org/), along with [Mockito](https://site.mockito.org/) as a mocking framework. Tests can be run in the backend Docker container by running `./gradlew clean test`.

#### Branches

See all branches for the Yatdl project here: [Yatdl Branches](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/yatdl/-/branches/all)

During this sprint, our team began a naming convention as follows for our branches:

- feature/{branch-name} for tasks related to developing new features.
- improvement/{branch-name} for tasks related to improving existing code.
- bugfix/{branch-name} for tasks related to developing bug fixes.

Where {branch-name} is a concise, descriptive purpose of the branch.After a branch is merged into main (through a merge request), they are deleted. This method ensures the repository does not become crowded as more development occurs.
</details>

## Scrum

<details>
<summary>Click to expand</summary>

- Scrum Master: Ben Saunders-Henning
- Product Owner Representative: Jordan Fulawka
- Developers: Joel Harder, Keiji Luu, Luke Tremble, and Prateek Prateek

[Sprint two board](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1132?iteration_id=700)

#### Stand Up Meetings

Meetings take place weekly on Mondays and Wednesday at 10am, through Teams. This week, meetings occured on September 16th and September 18th. The majority of the team members did not have any blockers. Some required time to familiarize themselves with the technologies (including testing frameworks and React). The only blocker is as follows:

###### September 16th

- Ben: Despite all the Gitlab issues being created, they do not all show up in the issue board for sprint 2. Going to explore why this is occuring.

###### September 18th

- Ben: Unable to determine why some issues do not appear in the issue board for sprint 2. A suggestion for next sprint is to create all issues directly in the issue board, rather than creating them in the “Issues” section of GitLab. This should link all issues to the Sprint 3 issue board. If any issues need to be broken down, create the broken down tasks as individual issues, and then link them (rather than creating them as links).

Please see the Team Aquametric processes (code reviews, branching, meeting schedules) here: [Team Processes and Reviews](Aquametric-Processes)

- Merge requests page for this repository: [Merge Requests](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/merge_requests?scope=all&state=all)

</details>

