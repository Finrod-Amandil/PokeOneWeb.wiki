# Overview
For the project **PokeOneWeb** we decided to choose a reduced version of the Gitflow branching model. It contains 3 types of branches. A master-branch, a development-branch and feature-branches. More information about Gitflow can be found [here](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

# Branches
## Master
The [master-branch](https://github.com/Finrod-Amandil/PokeOneWeb/tree/master) is the parent branch of the development-branch. It stores the **official** release-history. A new release on the master-branch is created via a pull-request from the development-branch.

## Development
The [development-branch](https://github.com/Finrod-Amandil/PokeOneWeb/tree/development) serves as integration branch for feature-branches. It contains the complete history of new features.

## Feature
For every new feature a new feature branch should be created. When a feature is complete it gets merged back into the development-branch by a pull-request which has to be reviewed by at least 1 other person. The parent of a feature-branch is always the development-branch. A feature-branch should **never** interact directly with the master-branch. The **naming convention** for feature branches is ***feature/POK-###-my-new-featurename*** where ### is the corresponding User Story number. The prefix *feature/* helps for the easy recognition of feature-branches.