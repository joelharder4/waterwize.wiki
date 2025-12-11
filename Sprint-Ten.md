## Table of Contents

1. [Participants](#participants)
2. [Development](#development)

- [Design](#design)
- [Design Patterns](#design-patterns)
- [Technical Debt](#technical-debt)

2. [Technology Use](#technology-use)

- [Testing](#testing)

## Participants

All team members will be participating in this sprint.

## Development

<details>
<summary>click to expand</summary>

### Design

Please see [Design](Design).

### Design Patterns

Please see [Design Patterns](design-patterns).

### Technical Debt

- [Technical Debt Remediation](Technical-Debt-Remediation)

</details>

## Technology Use

<details>
<summary>Click to expand</summary>

### Testing

* **Backend-Database Testing**

  **Current Isolation Tests for Backend Components Interacting with the Database** 

  The current approach for testing the backend components that interact with the database focuses on ensuring that backend logic works as expected without having an actual database. We do this by using an in-memory database (H2).

  For example, in our ContaminantRepositoryIntegrationTest, we use the H2 in-memory database that replaces the actual MariaDB database. This allows us to test how the backend behaves when interacting with a database without having to set up a real one. 

  The goal of these isolation tests was to verify that the Spring Boot backend can handle API requests correctly without depending on real database responses. Looking at our tests, for example, fetchAllContaminantsAndCount() in ContaminantRepositoryIntegrationTest checks that the number of contaminants in the mock database is as expected, then, in addNewContaminant(), the test ensures that a new contaminant can be added, saved to the database, and retrieved correctly, all while using the mocked H2 database. This confirms that database operations like save and retrieve are functioning correctly without the need for a real database. 

  **How These Isolation Tests are Expanded into Integration Tests**

  These isolation tests are expanded into integration tests by replacing the mock database with an actual MariaDB database. This helps us see whether our backend behaves as it should with real data. For example, in ContaminantRepositoryIntegrationTest, instead of testing it with H2, we test by running the backend with a real database instance. This ensures that the backend is able to handle real-world queries. 

  **Improvements**

  Right now, in our test cases, we have static mock data. One thing we can do is use some tools that could help generate more realistic data with which we could do our testing. This will allow us to test with a diverse set of data. 
* **Frontend-Backend Testing**

  **Current Isolation Tests for Frontend Components and How They Interact with Backend Endpoints** 

  Right now, we are testing our frontend components in isolation from the actual backend by using mock API responses. This allows us to focus mainly on the frontend functionality without having to worry about the backend. For example, we are using the Mock Service Worker (MSW) to intercept API requests from the front end and respond with predefined mock JSON data. We have tests like Map Points and Facility Emission Data that check whether the fronted can correctly display the locations and the emission information based on the mock responses from MSW. 

  In our tests, for example, we are simulating the retrieval of stream locations and mission data. These tests ensure the front end handles the data it receives and updates the UI accordingly, independent of the backend's availability. 

  **How These Isolation Tests Transition into Integration Tests for Full Frontend-Backend Interactions**

  We expand our isolation tests into integration tests by replacing the mock data with actual responses from our backend. So, instead of using MSW to simulate the API responses, we connect the frontend to a real backend to see how it behaves with the real data. 

  For example, instead of using mock emission data, the frontend will make real API calls to the backend and receive actual data from the server. This lets us test the full stack—both the frontend and the backend—ensuring they work together as expected.

  **Improvements**
* **Python Data Fetcher Testing**

  **Current Isolation Tests for Python Data Fetcher** 

  Currently, we haven't implemented tests for the Python Data Fetcher, but we do have a plan in place for how we would approach isolation and testing its core functionalities. The idea behind the isolation tests is to check that the fetcher works independently without relying on the backend or the database.

  To do this, we'll mock the external service that the fetcher will talk to. Instead of real APIs, we will simulate the responses with predefined mock data, just like we did for our front-end testing. This way, we will be able to test whether the fetcher correctly processes the data it receives and is able to handle errors properly. 

  **How These Isolation Tests Evolve into Integration Tests**

  Once we have tested the fetcher's basic functionalities, we'll move on to integration testing. We will test how the fetcher works when it's connected to the backend and the database. 

  With these tests, we are trying to ensure that the fetcher can actually fetch data from the external service, check that it sends the data to the backend in the correct format and verify that data is correctly inserted into the database.

  **Improvements**

  One thing again that we can do is instead of static mock data, we can use stubs that return more realistic data. These stubs would help in testing different scenarios so that we can make sure the fetcher handles all these cases correctly. 

- [Consolidated Testing Roadmap](testing-roadmap)

</details>

