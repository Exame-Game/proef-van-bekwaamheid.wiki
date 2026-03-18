# Gitflow Strategy

This project uses a structured branching model to maintain stability.

## Branching Model
* main: Contains stable, production-ready code.
* develop: The main integration branch for ongoing development.
* feature/branch-name: Used for developing individual features.
* hotfix/branch-name: Used for immediate fixes to the main branch.

## Pull Request Process
* Features are developed on feature branches.
* Pull requests must be reviewed before merging into develop.
* All merges to develop must pass automated pipeline checks.