## Table of Contents

1. [Development](#development)
   - [System Architecture](#system-architecture)
   - [User Stories Completed](#user-stories-completed)
   - [Team Activity](#team-activity)
2. [Technology Use](#technology-use)
   - [Design](#design)
   - [Code Quality](#code-quality)
   - [Deployment](#deployment)
3. [Scrum Process](#scrum)
4. [Visualizations](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Visualizations)

## Development

<details>
<summary>Click to expand</summary>

### System Architecture

[Link](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Architecture)

### User Stories Completed

User Story 1: Interactive Air Emission Icons

- As a user, I would like to be able to click on air emission facility icons on the map to view pollutants so that I can view detailed information about their impact.
- [waterwize#46](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/46 "Interactive Air Emission Icons")

User Story 2: Interactive Stream Monitoring Station Icons

- As a user, I would like to be able to click on different stream monitoring stations on the map and view their stream water quality so that I can see what they're contaminated with and any other information that pertains to the stream
- [waterwize#47](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/47 "Interactive Stream Monitoring Station Icons")

The deployment server can be viewed [here](https://aquametric.socs.uoguelph.ca/). Our working user stories will be able to be viewed on the map when interacted with, and a popup appears with information about the source.

### Team Activity

* [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/milestones/1#tab-issues)
* [Group Productivity Analytics](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/analytics/productivity_analytics?group_id=cis3760f24/aquametric&merged_after=2024-09-25T00:00:00Z&merged_before=2024-10-24T23:59:59Z)
* [Group Contribution Analytics](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/contribution_analytics)

</details>

## Technology Use

<details>
<summary>Click to expand</summary>

### Design

The design page can be found [here](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Design#uml-class-diagrams)

### Code Quality

* [Frontend Analysis](https://sonarqube.socs.uoguelph.ca/dashboard?id=aquametric_frontend)
* [Backend Analysis](https://sonarqube.socs.uoguelph.ca/dashboard?id=aquametric_backend)
* [Fetcher Analysis](https://sonarqube.socs.uoguelph.ca/dashboard?id=aquametric_fetcher)

Regarding the presence of technical debt in the frontend portion of the project, a big area of improvement is to ensure higher test coverage for the code, as the coverage is relatively low and ensuring greater test coverage can help catch and prevent issues while developing. ![Screenshot_2024-10-31_at_17.52.32](uploads/4ffc9d78e438c036e4c216c34aa6a1bd/Screenshot_2024-10-31_at_17.52.32.png) The SonarQube analysis for the frontend reported 9 issues total, with 6 issues being considered maintainability issues, 2 issues being considered reliability issues and 1 issue that is considered both a maintainability and reliability issue. These issues can be attributed to 2 different clean code attributes, which are consistency and intentionality.  The more severe issues relate to bad or improper practice, such as the issue regarding [using array indices for keys in React list components](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/49 "Frontend: Replace array indices for React element keys with unique IDs"). This issue was raised during the analysis as using array indices could cause problems if the order of items change, leading to potential performance issues. In SonarQube, this issue is considered a maintainability and intentionality issue, therefore resolving this issue will improve performance, readability of the code, and ensure that the code does exactly what it is supposed to do. Another issue caught by SonarQube is the [use of non-native interactive elements](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/48 "Frontend: Replace interactive div element with a native interactive element"), which is considered a reliability, maintainability and consistency issue. This is due to the fact that it is not standard to use interactive handlers on non-interactive elements in HTML. Other issues with the frontend are considered low impact, such as [redundant import statements](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/52 "Frontend: Remove/Merge redundant import statements") and [incorrect naming for functions or useState getter and setter pairs](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/51 "Frontend: Ensure consistent naming for useState getter and setter pairs").  The analysis also reported 3 security hotspots to look out for and ensure are safe, such as making sure that in the Dockerfile that running with root as the default user is safe.

![Screenshot 2024-10-31 at 18.13.25.png](uploads/201429bccd09a7f181456aea246906d4/Screenshot_2024-10-31_at_18.13.25.png){width="1166" height="468"}

The SonarQube analysis for the backend reported 3 maintainability issues, however these issues mainly dealt with [removing unused imports from various parts of the backend code](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/53 "Backend: Remove unused imports from backend code") and were classified as having a low impact on maintainability. Adding test coverage which is currently lacking for the backend codebase would also help address technical debt.

![Screenshot 2024-10-31 at 18.14.02.png](uploads/18e5dc802464eb06c9ad8862054ebb51/Screenshot_2024-10-31_at_18.14.02.png){width="1170" height="487"}

The SonarQube analysis for the fetcher reported 7 issues, with 6 being maintainability issues and 1 issue being both a maintainability and reliability issue. Regarding severe issues with the fetcher code, one issue is having [multiple RUN instructions in the Dockerfile](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/55 "Fetcher: Merge multiple RUN instructions into 1 RUN instruction"), which is flagged as a maintainability and consistency issue. Merging multiple RUN instructions into 1 RUN instruction will reduce the final image build time and size, therefore improving maintainability, readability, and performance. Another more severe issue is the [lack of an exception class to catch/reraise an exception](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/54 "Fetcher: Specify exception class to catch or reraise exceptions") if it occurs, which is flagged as a maintainability and intentionality issue. In the analysis, it is mentioned that it is better to catch specific exceptions instead of indiscriminately catching every exception. By defining an exception class, it ensures that specific exceptions can be handled correctly or raised if need be. Another issue with the fetcher is ensuring that the [cache is removed or stored after installing packages](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/56 "Fetcher: Remove cache after installing packages in Dockerfile") in Dockerfile as the cached index from Dockerfile is redundant and should be removed or stored somewhere else in order to reduce the size of the Docker image. [Using exec form for the CMD instruction](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/57 "Fetcher: Replace shell form CMD instruction with exec form CMD instruction") in the Dockerfile is also another more severe issue; it is better to use the exec form to avoid invoking a shell and the potential problems that can arise from it. The analysis for the fetcher also reported security hotspots to watch out for, similar to the ones reported for the frontend, such as ensuring that the default user being root is safe. Another security hotspot noted by the analysis is storing any api-keys or secrets as a string in the source code, as storing this information in the source code makes them susceptible to being exposed. 

### Deployment

Deployment instructions can be found [here](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Deployment-Instructions)

</details>

## Scrum

<details>
<summary>Click to expand</summary>

### User Stories

User Story 1: Interactive Air Emission Icons

- As a user, I would like to be able to click on air emission facility icons on the map to view pollutants so that I can view detailed information about their impact.
- [waterwize#46](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/46 "Interactive Air Emission Icons")

User Story 2: Interactive Stream Monitoring Station Icons

- As a user, I would like to be able to click on different stream monitoring stations on the map and view their stream water quality so that I can see what they're contaminated with and any other information that pertains to the stream
- [waterwize#47](https://gitlab.socs.uoguelph.ca/cis3760f24/aquametric/waterwize/-/issues/47 "Interactive Stream Monitoring Station Icons")

### Boards and Documentation

[Sprint 7 Issue Board](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1278?iteration_id=705)

[Tech Task Board](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1285?label_name%5B%5D=Technical%20Debt)

[Product Backlog](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/boards/1050)

[Sprint 7 Scrum Meeting Documentation](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Scrum-Meetings#sprint-7)

</details>

