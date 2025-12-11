# Scrum Meetings

## Table of Contents

1. [Meeting Information](#meeting-information)
2. [Schedule](#schedule)
3. [Meeting Notes](#meeting-notes)
   - [Sprint 3](#sprint-3)
   - [Sprint 4](#sprint-4)
   - [Sprint 5](#sprint-5)
   - [Sprint 6](#sprint-6)
   - [Sprint 7](#sprint-7)
   - [Sprint 8](#sprint-8)
   - [Sprint 9](#sprint-9)

## Meeting Information

Scrum meetings are held virtually over Microsoft Teams and last no longer than 15 minutes. During a scrum meeting, each person on the team will share what they have worked on since the last meeting and what they are planning to have done by the next meeting.

Attendance to scrum meetings is mandatory unless sufficient notice has been given.

## Schedule

Our team has 2 scrum meetings every week:

- Monday at 10:00 AM
- Wednesday at 10:00 AM

Additionally, we also meet during the lab time to do sprint planning:

- Friday at 3:30 - 5:20 PM

## Meeting Notes

### Sprint 3

- Monday September 23, 2024
  - **Did Not Attend:** N/A
  - All issues were created and assigned on Gitlab.
  - New fetcher container was created and merge request is open, but it needs to be reviewed.
  - Added due date field to notes.
- Wednesday September 25, 2024
  - **Did Not Attend:** N/A
  - Most people had lots of work to do for other courses so there was not much time for development.
  - Added the fetcher container to the deploy compose file (previously was only in the development one).
  - The test coverage metrics in the CI are done for backend. Frontend is in progress.
  - A fix for a visual bug with due dates is waiting to be reviewed.
  - FastAPI data fetcher is mostly done, but still in progress.

### Sprint 4

- Friday September 27, 2024 (Sprint Planning, Sprint 3 Retrospective)
  - **Did Not Attend:** N/A
  - Retrospective
  - Selection of Project
  - Role schedule created
  - Created list of application features
- Monday September 30, 2024 (Standup and Backlog Refinement)
  - **Did Not Attend:** N/A
  - Docker container setup not started yet. No blockers or other updates during standup. Need to start creating the base Docker services.
  - Combined the best Epics into WaterWize Epics.
  - Broke down top priority Epic into User Stories.
  - Prioritized User Stories.
  - Discussed top priority User Stories and assigned story points to top two.
  - Added Acceptance Criteria to top two User Stories. Assigned the Acceptance Criteria of the remaining user stories as tasks during the sprint to each member of the team.
- Wednesday October 2, 2024 (Standup and Issue Discussion)
  - **Did Not Attend:** N/A
  - Docker container setup not started yet. No blockers or other updates during standup. Need to start creating the base Docker services.
  - Discussed Project Pitch and Description.

### Sprint 5

- Friday October 4th, 2024 (Sprint Planning, Sprint 4 Retrospective)
  - **Did Not Attend:** N/A
  - Discussed which 2 user stories to be completed this sprint.
  - Created issues for all tasks to be done for this sprint.
  - Looked over System Architecture documentation.
  - Sprint 4 Retrospective:
    * Task decomposition done well.
    * Create a deployment issue.
    * The idea of creating deployment branch prior to merging to main was brought up as an idea in order to ensure everything is functioning correctly.
- Monday October 7th, 2024 (Standup and Backlog Refinement)
  * **Did Not Attend:** N/A
  * Created acceptance criteria and descriptions for all tasks and issues this print.
  * Updated frontend dependencies to more recent versions.
  * Added dos2unix to backend Dockerfile.
  * Started creating System Architecture diagrams.
  * Added direct connection between fetcher and database.
  * Modify fetcher to fetch data mostly done, blocked by Modify database to store data issue.
- Wednesday October 9th, 2024 (Stand Up and Issue Discussion)
  * **Did Not Attend:** N/A
  * SQL Tables created for the data.
  * Frontend UI for the home page finished.
  * Issue with Leaflet: Leaflet takes a set of coordinates, but for the data service, street addresses are returned instead, need to find a solution/workaround for this.

### Sprint 6

- Friday, October 18th, 2024 (**Sprint Planning**, **Sprint 5 Retrospective**)
  - **Did Not Attend:** N/A
  - **Sprint 5 Retrospective:**
    * User Stories Breakdown: Current user stories are too large, decided to split them into smaller, more manageable tasks. 
    * To create a separate development branch for merging features, fixes and bugs. This branch will be the integration point before merging into the deployment branch
    * Revise the endpoint names based on the feedback from Sprint 5
  - **Sprint 6 Planning:**
    * User stories were broken down into smaller tasks.
    * Discussed which two user stories to implement in this sprint.
    * Created issues for all tasks to be done for this sprint. 
- Monday, October 21st, 2024 (**Standup and Backlog Refinement**)
  * **Did Not Attend:** Keiji
  * Clarified the split user stories 
  * Still looking at implementing the icons on the frontend, and data retrieval from the backend. 
  * Discussed the issue of geocoding. 
- Wednesday, October 23rd, 2024 (**Stand Up and Issue Discussion**)
  * **Did Not Attend:** N/A
  * Identified the issues with the API changes and fixed them 
  * Frontend - Working on Air Quality/Stream Stations Icon display
  * Backend - Working on the data retrieval for air quality and stream stations. 
  * In progress - UML Class diagrams
  * For UML Sequence diagrams, need to double-check things before adding them to GitLab
  * CRON job completed, testing left 
  * Proposed an idea to solve the issue of geocoding. 

### Sprint 7

- Friday, October 25th, 2024 (**Sprint Planning**, **Sprint 6 Retrospective**)
  - **Did Not Attend:** N/A
  - **Sprint 7 Planning**
  - Decided next steps for application and settled on which user stories we wanted to complete for upcoming sprint
  - Broke down "Interaction Map Popups" user story into two smaller stories that each focused on a single emission source instead
  - Created tasks that pertained to each story and allocated tasks to play into individual strengths 
  - **Sprint 6 Retrospective:**
  - Consensus that sprint felt slightly disorganized, likely due to sprint issues on gitlab were not posted until mid-week
  - Task decomposition was well done, no one felt overwhelmed or overworked
  - Good teamwork and communication, especially between those working on the API issues; aiming to keep this standard
- Monday, October 28th, 2024 (**Standup Meeting**)
  - **Did Not Attend:** N/A
  - Made small tweaks to structure of our program, such as calculating averages through a stored procedure instead of in the fetcher
  - Found some streams that don't have matching id's in the coordinate look-up table, investigating this
  - Having some more issues with the geocoding, only have a single API key which limits our usage; ongoing issue that we are looking into
  - All other tasks are coming along smoothly
- Wednesday, October 30th, 2024 (**Standup Meeting**)
  - **Did Not Attend:** N/A
  - Discussed other possible visualizations to show, e.g. line chart showing a single contaminant's concentration overtime 
  - Bug with fetcher, when rows with duplicate ID's are updated fetcher throws error saying it can't overwrite 
  - Found solution for geocoding API, implemented a wrapper that allows us to make more requests
  - No other outstanding issues

### Sprint 8

- Friday, November 1st, 2024 (**Sprint Planning**, **Sprint 7 Retrospective**)
  - **Did Not Attend:** N/A
  - **Sprint 8 Planning**
  - Decided next steps for application and settled on which user stories we wanted to complete for upcoming sprint
  - Broke down a graph visualization (bar graph) user story into two smaller stories that each focused on a single aspect (research, implementation)
  -  - Broke down a stream popup user story into many smaller stories that each focused on a single aspect of implementation
  - Created tasks that pertained to each story and allocated tasks to play into individual strengths 
  - **Sprint 7 Retrospective:**
  - Consensus that sprint felt disorganized, due to sprint issues on gitlab were not posted until mid-week
  - Task decomposition was well done relatively well. Luke felt his tasks were slightly too large for the sprint. 
  - Good teamwork and communication. Tasks completed before the deadline.
- Monday, November 4th, 2024 (**Standup Meeting**)
  - **Did Not Attend:** N/A
  - Majority of tasks had not begun yet. Busy school week.
  - Joel created integration testing plan (P1). Begun implementation for the Frontend.
- Wednesday, November 6th, 2024 (**Standup Meeting**)
  - **Did Not Attend:** N/A
  - Issue implenting frontend integration testing plan. Joel discovered the issue was related to React-Leaflet, and implemented a fix. 
  - Integration tests ran.
  - Added a testing library to the fetcher.
  - Begun work on user story two (stream popups). 
  - Fetcher modified with more efficient database insertion.
  - System acceptance tests ran.

### Sprint 9

- Friday, November 8th, 2024 (**Sprint Planning**, **Sprint 7 Retrospective**)
  - **Did Not Attend:** N/A
  - **Sprint 9 Planning**
  - Decided next steps for application and settled on which user stories we wanted to complete for upcoming sprint
  - Broke down a stream popup user story into many smaller stories that each focused on a single aspect of implementation
  - Created tasks that pertained to each story and allocated tasks to play into individual strengths 
  - **Sprint 8 Retrospective:**
  - Task decomposition was well done relatively well.
  - Joel felt like his tasks were too much work.
  - Good teamwork and communication when tasks were stalled.
- Monday, November 11th, 2024 (**Standup Meeting**)
  - **Did Not Attend:** N/A
  - Majority of tasks had not begun yet. Busy school week.
  - Gitlab issues have not been created yet. Joel is going to add them some time today.
  - Ben starting to implement the backend in isolation integration test plan.
- Wednesday, November 13th, 2024 (**Standup Meeting**)
  - **Did Not Attend:** N/A
  - Code smells for frontend has been identified and will be done today because it is a small change
  - Backend integration tests taking longer than expected, but close to working
  - Trying to speed up fetching stream parameter averages from the backend to the frontend
  - ran one of the SAT runs