# Table of Contents

- [Test Runs](#Test-Runs)
  - [Integration Test Execution - November 5th](#Integration-Test-Execution---November-5th)
  - [System Acceptance Test Execution - November 5th](#System-Acceptance-Test-Execution---November-5th)
  - [System Acceptance Test Execution - November 8th](#System-Acceptance-Test-Execution---November-8th)
  - [System Acceptance Test Execution - November 12th](#System-Acceptance-Test-Execution---November-12th)
  - [System Acceptance Test Execution - November 14th](#System-Acceptance-Test-Execution---November-14th)
- [Integration Test Plan Part 1 - Isolated Containers](#Integration-Test-Plan-Part-1---Isolated-Containers)
  - [1. Testing the Frontend in Isolation](#1-Testing-the-Frontend-in-Isolation)
  - [2. Testing the Backend in Isolation](#2-Testing-the-Backend-in-Isolation)
  - [3. Testing the Data Fetcher in Isolation](#3-Testing-the-Data-Fetcher-in-Isolation)
- [Integration Test Plan Part 2 - Service-by-Service Testing](#Integration-Test-Plan-Part-2---Service-by-Service-Testing)
  - [1. Frontend & Backend with Mocked Database](#1-Frontend--Backend-with-Mocked-Database)
  - [2. Backend & Database with Mocked Frontend](#2-Backend--Database-with-Mocked-Frontend)
  - [3. Data Fetcher & Database](#3-Data-Fetcher--Database)
- [Integration Test Plan Part 3 - Full Stack Test](#Integration-Test-Plan-Part-3---Full-Stack-Test)
  - [Frontend, Backend, and Database](#Frontend-Backend-and-Database)
- [System Acceptance Testing Plan](#System-Acceptance-Testing-Plan)
  - [Test Suite: Map Use](#Test-Suite-Map-Use)
  - [Test Suite: Time Period Selector](#Test-Suite-Time-Period-Selector)
  - [Test Suite: Graphs](#Test-Suite-Graphs)

# Test Runs

- [Integration Test Execution - November 5th](Integration-Test-Execution-1)
- [System Acceptance Test Execution - November 5th](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Acceptance-Test-Execution-1)
- [Integration Test Execution - November 8th](Integration-Test-Execution-2)
- [System Acceptance Test Execution - November 8th](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Acceptance-Test-Execution-2)
- [System Acceptance Test Execution - November 12th](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Acceptance-Test-Execution-3)
- [System Acceptance Test Execution - November 14th](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/System-Acceptance-Test-Execution-4)

# Integration Test Plan Part 1 - Isolated Containers

## 1. Testing the Frontend in Isolation

**Objective:** Test the frontend’s core functionality without connecting to the actual backend. Use mock API responses to simulate backend behavior.

**Tools:** [Mock Service Worker (MSW)](https://mswjs.io/docs/) for TypeScript frontend.

**Test Cases:**

- Map Points Tests: Retrieve the locations (latitude & longitude) for various streams and air emission facilities by using pre-defined JSON mock data.
- Facility Emission Data Tests: Retrieve details about various emission types and sources and displays them on the map using pre-defined JSON mock data.

**Steps:**

1. **Mock API Endpoints:** Set up MSW to intercept API requests in the front end and respond with predefined JSON data for each core functionality.
2. **Execute Tests:** Run front-end test cases with Jest and React Testing Library, verifying UI updates and error handling.
3. **Validate Output:** Check that the front end behaves as expected, displaying markers and showing correct emission data.

**Notes:**

- Integration tests are located in the same directory as unit tests. In order to differentiate them, use `*.int.test.tsx` for integration tests, and `*.unit.test.tsx` for unit tests.

## 2. Testing the Backend in Isolation

**Objective:** Verify that the Spring Boot backend can handle API requests correctly. Use mocks and in-memory database (H2) to simulate the database layer without MariaDB.

**Tools:** Spring Boot test framework, H2 database.

**Test Cases:**

- **Retrieve Data from Database:** Ensure the server responds to incoming requests by fetching and returning the appropriate data from the database.

**Steps:**

1. **Use H2 to Mock the Database:** Replace MariaDB with a mock database using H2.
2. **Run Backend Unit Tests:** Write and execute unit tests in JUnit to validate each service and repository layer separately.
3. **Validate Responses:** Confirm that the API endpoints return the correct data from the mock database and that they are in the proper JSON format.

## 3. Testing the Data Fetcher in Isolation

**Objective:** Verify that the Data Fetcher can handle fetching from a data service and inserting data into the database correctly and without errors.

**Tools:**

**Test Cases:**

- **Fetch and Insert Data:** Ensure that the Data Fetcher can correctly receive and handle data from the data service, and that it can insert that data into the proper tables in the database without errors.

**Steps:**

1. Use \_**\_ to mock the Data Service, and \_**\_ to mock the Database.
2. Fetch the mock data from the mock data service.
3. Insert the data into the mock database.

# Integration Test Plan Part 2 - Service-by-Service Testing

## 1. Frontend & Backend with Mocked Database

**Objective:** Test Frontend and Backend communication by replacing the mocked api responses with the real Sprint Boot Container, while still mocking the Database using H2.

**Steps:**

1. Start the Backend with H2: Run the Backend and have it mock the database using H2.
2. Run Frontend Tests: Execute the tests from [Frontend in Isolation](#1.-Testing-the-Frontend-in-Isolation) section without mocking the backend.
3. Validate Correct Responses: Confirm that the Frontend handles all requests and responses correctly and without errors.
4. Simulate Backend Errors: Verify that the Frontend is able to correctly handle responses with error codes by intentionally giving a bad response.

## 2. Backend & Database with Mocked Frontend

**Objective:** Test the Sprint Boot backend with the MariaDB database and make sure that it is reading and writing data correctly.

**Steps:**

1. Start Backend with Database: Connect the Spring Boot Backend to a MariaDB test instance.
2. Run Tests on Backend: Execute tests on Backend to verify all services work and are consistent with the Database.
3. Database Validation: Make sure that all data persists as expected, all constraints hold, everything that you expect to exist exists, and nothing more.

## 3. Data Fetcher & Database

**Objective:** Test the Python Data Fetcher with the MariaDB Database and make sure that it is writing data correctly. Use a Mock data service for fetching

**Steps:**

1. Start the Fetcher with Database: Connect the Data Fetcher to a MariaDB test instance.
2. Run Tests on the Fetcher: Execute tests on the Data Fetcher using the mock data service to verify all services work and are consistent with the Database.
3. Database Validation: Make sure that all data persists as expected, all constraints hold, everything that you expect to exist exists, and nothing more.

# Integration Test Plan Part 3 - Full Stack Test

## Frontend, Backend, and Database

**Objective:** Test the fully integrated application with the Frontend connected to the Backend and Database, not using any Mocks.

**Steps:**

1. Start all containers: Start the Frontend, Backend, and Database containers using a tool like Docker Compose.
2. Execute all Test Cases: Run all the test cases from Frontend and Backend, as well as any Database tests if there are any.
3. Verify Data Integrity and Consistency: Confirm that all data transferred between the containers is handled correctly. Make sure that the Frontend is able to send a request to the Backend where it responds with data from the Database.

# System Acceptance Testing Plan

## Testing Suite: Map Use

**Test Case 1: Map Functionality**

Description: Verify map is functioning correctly.

Preconditions: N/A

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to the home page. | Home page loads, icons for the different items on the map loads. |
| 2 | Explore the map by clicking and holding on the map and dragging the cursor around the map. | Map shifts in the direction being dragged, allowing user to see more areas on the map. |

**Test Case 2: Clicking on Map Icons**

Description: Verify that the user can click on icons and view information about items on the map.

Preconditions: N/A

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to the home page. | Home page loads, icons for the different items on the map load. |
| 2 | Click on an icon on the map. | Pop-up showing more details on what the icon represents appears. |

## Test Suite: Time Period Selector

**Test Case 3: Picking a Start Date**

Description: Verify that the user can choose a valid start date.

Preconditions: N/A

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to the home page. | Home page loads. |
| 2 | Click on Start Date Picker. | Start Date Picker displays date format. |
| 3 | Enter in value for the start date. | Inputted start date is displayed in the Start Date Picker. If it is not valid, the Start Date Picker will be outlined in red. |

**Test Case 4: Picking End Date**

Description: Verify that the user can choose a valid end date.

Preconditions: N/A

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to the home page. | Home page loads. |
| 2 | Click on End Date Picker. | End Date Picker displays date format. |
| 3 | Enter in value for the end date. | Inputted end date is displayed in End Date Picker. If it is not valid, the End Date Picker will be outlined in red. |

## Test Suite: Graphs

**Test Case 5: Viewing Detailed Graph Information**

Description: Verify that the user can view values for the bars on the graph.

Preconditions: N/A

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to the home page. | Home page loads, graph loads. |
| 2 | Move cursor over bars on the bar graph. | Pop-up appears giving details on what the bars represent |

**Test Case 6: Filtering Graph**

Description: Verify that the user can filter what information is shown on the graph.

Preconditions: N/A

| Step | Action | Expected Outcome |
|------|--------|------------------|
| 1 | Navigate to the home page. | Home page loads, graph loads. |
| 2 | Click on coloured boxes in the graph's legend. | Bars of the clicked colour will be removed/included in the graph. |

