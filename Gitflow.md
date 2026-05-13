# Gitflow Strategy

This project uses a structured branching model to maintain stability.

## Branching Model
* main: Contains stable, production-ready code.
* develop: The main integration branch for ongoing development.
* feature/branch-name: Used for developing individual features.
* art/branch-name: Used for creating and integrating art assets.
* hotfix/branch-name: Used for immediate fixes to the main branch.
* release/branch-name: Used for preparing releases, including final testing and bug fixes.

## Pull Request Process
* Features are developed on feature branches.
* Pull requests must be reviewed before merging into develop.
* All merges to develop must pass [Code Conventions](https://github.com/Exame-Game/proef-van-bekwaamheid/wiki/Coding-Conventions) checks.
## pull Request Format:
### PR Name has to be the feature (e.g. `Player Animations`) Make sure to use capitals at the start of each word & create a PR Thread in the discord, pinging another dev to have then review the PR.
```
### Whats new?
- Player Movement
- JoyStick UI
- Movement Network sync

### How to Test
1. open the `VoorbeeldScene`
2. connect players to host
3. check if all movement and rotation is synced

### Details
Scene: `Scenes/VoorbeeldScene`
```

## Example In Preview
### Whats new?
- Player Movement
- JoyStick UI
- Movement Network sync

### How to Test
1. open the `VoorbeeldScene`
2. connect players to host
3. check if all movement and rotation is synced

### Details
Scene: `Scenes/VoorbeeldScene`