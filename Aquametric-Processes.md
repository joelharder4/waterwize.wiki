## Stand-Up Meetings

Meetings will take place weekly on Mondays and Wednesday at 10am, through Teams. Members that are not able to attend must update the team on their progress through the Teams chat room as soon as possible.

## Git Branching

Branching should occur when implementing a new feature, adding improvements, or working on a bug fix.

Branch names should be consise and descriptive, and be prefixed. Prefixes include:

- feature: Branches for developing new features.
- improvement: Branches for improving existing code.
- bugfix: Branches for developing bug fixes.

Examples include:

- feature/list-color-change
- bugfix/add-note-error
- improvement/refactor-notes-ui

While developing on a branch, create frequent commits. Regularly sync with main branch.

## Code Review & Approval Process

### Merge Requests

- Must assign at minimum two reviewers (must be in group Aquametric)
- Reviewers must insepct all code changes. Code changes must adhere to all rules in the review checklist below.
- Must sync with main branch prior to adding reviewers.

In the event that a reviewer is satisfied that a merge request has passed all the above checks, they can approve it.

In the event that a reviewer is not satisfied with a merge request, they must describe why using Gitlab comments and questions (not through Teams!). Comments should describe the issue(s) that they have encountered, and if applicable, provide an opinion on a solution. The developer that created the merge request must review all comments, responding if necessary. They must implement changes to correct the issues, and notify the reviewer(s) when that occurs. This process may occur several times until each reviewer is satisfied with the merge request.

Once each reviewer is satisfied with a merge request, the developer merges the changes. In the event that the developer is unable to do so (e.g. losing internet access on a Thursday), another team member must merge the changes.

### Review Checklist <checklist>

- Structure
  - Are the code changes consistent with the current structure of the application?
  - Is the code organized in a manner that promotes readability?
- Conventions
  - Do all changes adhere to the coding conventions?
  - Do all changes pass through the Linters without error?
  - Do the names of new classes/functions/variables describe their purpose?
- Functionality
  - Does the code correctly implement the required functionality?
  - Does the code pass all its initial requirements?
  - Does the code handle edge cases?
  - Are error handling and input validation in place?
- Documentation
  - Are descriptive comments included?
    - Do they describe the "why"?
    - Are they easy to understand?
  - Are Javadoc comments included (if applicable)?
- Testing
  - Are unit tests included (if applicable)? Do they cover all relevant scenarios?
  - Do all tests pass?
  - If testing is applicable but not included, was another merge request created for tests?
- Performance
  - Does the code run in a reasonable amount of time?
- Security
  - Does input validation occur, where applicable?
  - Is sensitive data handled securely?
