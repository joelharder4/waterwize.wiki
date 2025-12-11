# Aquametric Coding Standards

Welcome to the Aquametric Coding Standards documentation. This guide outlines the coding practices our team adheres to in order to maintain high-quality code that is consistent, readable, and maintainable.

## Table of Contents
1. [Naming](#naming)
2. [Formatting](#formatting)
3. [Comments](#comments)
4. [Build Tools](#build-tools)
5. [Linters](#linters)
6. [Git Practices](#addendum-git-practices)

## Naming
### General Guidelines
- Use descriptive and concise names for variables, functions, and classes.
- Follow camel case for variable names (e.g., `userName`, `calculateTotal`).
- Use all capitals for constants (e.g., `PI`).

### Java-Specific Naming
- Use pascal case for class, interface, and Enum names (e.g., `LabEquipment`, `WaterBottle`).

### Typescript-Specific Naming
- Use camel case for variable, enum, and function names (e.g., `fooBar`, `barFoo`).
- Use pascal case for class and interface names (e.g., `FooBar`, `BarFoo`).

## Formatting
### General Guidelines
- Use 4 spaces per indentation level.
- Limit lines to 100 characters.
- Place opening braces on the same line (e.g., `if (condition) {`).
- Separate functions and classes with one to two blank lines.
- Ensure lines have no trailing whitespace.

### Java-Specific Formatting
- Use 4 spaces per indentation level.
- Keep the `import` statements at the top of the file, in alphabetical order.

### Typescript-Specific Formatting
- Use spaces for indentation, no tabs.
- Keep imports at the top of the file.

## Comments
### General Guidelines
- Use concise and descriptive comments.
- Use comments to explain why some logic exists.

### Java-Specific Comments
- Use Javadoc comments for variables, methods, and classes.

## Build Tools
### General Guidelines
- Ensure no build scripts are stored in the `src/` directory.

### Java-Specific Build Tools
- Use Gradle for dependency management and build automation.
- Maintain a `build.gradle' build script.

### Typescript-Specific Build Tools
- Use NPM for package management.

## Linters
### General Guidelines
- Linters are run as part of the CI pipeline.
- Fix all linter warnings and errors.

### Java-Specific Linters
- Use Checkstyle as the Java linter.

### Typescript-Specific Linters
- Use ESLint as the Typescript linter.


By adhering to these coding standards, Aquametric ensures that our codebase remains stable, consistent, and maintainable. These standards are reviewed frequently and updated to adapt to new best practices and tools.


# Addendum: Git Practices

This addendum outlines the Git practices followed by the Aquametric team. These practices ensure our version control process is as consistent and predictable as our coding standards.

## Git Practices
1. [Branching and Branch Naming](#branching-and-branch-naming)
2. [Merge Requests](#merge-requests)
3. [Pushing to Main](#pushing-to-main)
4. [CI Pipelines](#ci-pipelines)

## Branching and Branch Naming

Branching should occur when implementing a new feature, adding improvements, or working on a bug fix.

Branch names should be concise and descriptive, and be prefixed. Prefixes include:

- feature: Branches for developing new features.
- improvement: Branches for improving existing code.
- bugfix: Branches for developing bug fixes.

Examples include:

- feature/list-color-change
- improvement/refactor-notes-ui
- bugfix/add-note-error

While developing on a branch, create frequent commits. Regularly sync with main branch.

## Merge Requests

- Must assign at minimum two reviewers (must be in group Aquametric, and not the assignee(s))
- Reviewers must inspect all code changes. Code changes must adhere to all rules in @checklist.
- Must sync with main branch prior to adding reviewers.

In the event that a reviewer is satisfied that a merge request has passed all the above checks, they can approve it.

In the event that a reviewer is not satisfied with a merge request, they must describe why using GitLab comments and questions (not through Teams!). Comments should describe the issue(s) that they have encountered, and if applicable, provide an opinion on a solution. The developer that created the merge request must review all comments, responding if necessary. They must implement changes to correct the issues, and notify the reviewer(s) when that occurs. This process may occur several times until each review is satisfied with the merge request.

Once each reviewer is satisfied with a merge request, the developer merges the changes. In the event that the developer is unable to do so (e.g. losing internet access on a Thursday), another team member must merge the changes.

## Pushing to Main
### General Guidelines
- Do not push to main directly.
- Use merge requests when making any changes to the main branch.

## CI Pipelines
### General Guidelines
- Set up CI pipelines to run as merge requests are created.
- Include tests or static analysis in the CI pipeline.
- Address all CI pipeline failures.


---

By following these Git practices, Aquametric maintains a version control process that is organized and predictable, following our coding standards. These practices are reviewed and continuously updated to streamline our development process.

