# Merge Requests and Code Reviews

Welcome to the Aquametric Merge Request and Code Review Standards page. Here you will find detailed instructions on how we use merge requests and how we conduct code reviews.

## Table of Contents

1. [Merge Requests](#merge-requests)
2. [Code Reviews](#code-reviews)
3. [Additional Information](#additional-information)

## Merge Requests

- Changes are never pushed directly to the `main` branch. Instead, create a single branch for each issue and once it is ready, create a Merge Request.
- Merge Requests require approval from 2 users. You are required to assign at least 2 reviewers from Aquametric that are not the assignee(s).
- All pipelines must pass without errors.
- Before merging, you must sync your changes with the main branch and verify relevant functionality works correctly.


## Code Reviews

- As a reviewer, you must fetch the branch and test it thoroughly on your machine.
- If there are instructions for reviewers/manual testing in the merge request, make sure to test follow them.
- If you get an error, warning or another concern, leave a detailed comment on the merge request documenting what you did that made it break, and do not approve until it is resolved.


## Additional Information

Please refer to the [Git Standards](https://gitlab.socs.uoguelph.ca/groups/cis3760f24/aquametric/-/wikis/Code-Standards#merge-requests) section on the Code Standards page for more information.