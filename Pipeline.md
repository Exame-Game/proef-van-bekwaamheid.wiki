# Pipeline

Automation details for code quality and builds.

## Workflow
* Linting: Automatically checks code against Code Conventions.
* Testing: Runs unit tests to ensure no regressions.
* Building: Generates a playable build for the target platform (e.g., WebGL).

## Tools
* GitHub Actions is used for continuous integration.
* All code must pass the build step before being merged to develop.