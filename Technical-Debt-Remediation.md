## Highest priority:

### Back-end debt

Most of the technical debt tasks in the back-end are related to trivial things such as unused imports and the like, however due to the number of tasks we decided that they should be taken care of first. The majority of these tasks would take no longer than 5 minutes and overall it should not take longer than an hour to address these issues.

**Steps**

* Address issues with lack of @PathVariable Annotations with method parameters.
* Go through the substantial amount of unused imports and remove them from the Backend code.
* Add more test coverage for Backend for each controller and its methods.

## Medium priority:

### Front-end debt

There is not much debt left to be fixed on the front-end, however the debt that remains will require some fairly significant refactoring and is expected to take roughly an hour.

**Steps**

* Remove non-null assertions.
* In place of non-null assertions, add handling for cases where the variable is null.

## Lowest priority:

### Fetcher debt

The only remaining debt in the fetcher is to clean up some commented code, this has no effect on functionality and should take only a few minutes to remove.

**Steps**

* Remove and clean up any leftover debugging code and code that is commented out.

## Identified Technical Debt Issues

### Frontend

**Use of Non-Null Assertion**

<img width="772" height="92" alt="image" src="https://github.com/user-attachments/assets/a072b29e-2e2f-41b6-9969-285aa8d2eb42" />

* Affects scalability and readability due to how it does not account for cases where document,getElementById('root') could be null, and instead asserts that the container variable is not null without doing any handling for if it is null.
* The proposed solution would be to explicitly add handling for when the container variable is null and removing the non-null assertion.

### Backend

**Binding path variables to method parameter**

<img width="1056" height="314" alt="image" src="https://github.com/user-attachments/assets/e77ca450-f622-44c0-b120-ad65a081521d" />


* Affects code quality, maintainability, and performance as the lack of a @PathVariable annotation to the declaration of the method parameter may cause Spring Boot to disregard it, potentially causing issues in functionality.
* For solutions/strategies to remediate this issue, adding the @PathVariable annotation to the method parameters and ensuring this is done in the future will ensure Spring recognizes the method parameter and also helps improve readability and maintainability.

**More Test Coverage in Backend**

* More tests will help in ensuring code quality and performance, increasing development speed by being able to more quickly diagnose issues and bugs in the code.
* Ensuring higher code coverage by writing more tests for each class and its methods, while also ensuring that any edge cases are also covered.

### Fetcher

**Removing unnecessary code used for debugging/testing purposes**

<img width="1050" height="580" alt="image" src="https://github.com/user-attachments/assets/a4b5bfec-eb7e-4356-83e9-7c98292cbfe3" />

* Removing this code will help in improving readability and scalability, ensuring that leftover code used for testing/debugging won't be misconstrued as code needed for the project.