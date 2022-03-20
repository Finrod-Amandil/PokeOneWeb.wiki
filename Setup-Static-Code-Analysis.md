# Overview
We use [SonarCloud](https://sonarcloud.io/organizations/poke-one-web/projects) to automatically analyze our code-base to ensure a certain amount of code quality. For both parts of the project (Backend and Frontend) there is a separate project on SonarCloud. The usage of SonarCloud is free and the projects are publicly available.

## Quality Gates
To ensure a certain amount of quality we use the so-called Quality Gates which are in place to gatekeep new code in pull requests. With this, we want to guarantee that the new code that is not on the master branch is in a satisfying state concerning quality. Our Quality Gates specifications can be found [here](https://sonarcloud.io/organizations/poke-one-web/quality_gates/show/9).

## SonarCloud Tokens
The access-tokens to the SonarCloud projects are stored as Github repository secrets with the names `SONAR_TOKEN_API` and `SONAR_TOKEN_WEBAPP`. Through this the 

## Automation
We implemented the necessary steps in our [Github Actions](https://github.com/Finrod-Amandil/PokeOneWeb/tree/master/.github/workflows) to continuously ensure our code quality. The code will be analyzed on every execution of one of those actions.

## Code Coverage
The code coverage is generated based on the coded lines and the unit tests. After generating an overview will be displayed in SonarCloud as a percentage of the total lines being tested in unit tests. There also can be done a drill down to see which lines have been tested and which not.

### Backend
The backend is using `opencover` to report the code coverage. A report is generated for all test projects separately and is being imported to SonarCloud from the CICD pipeline automatically.

On a pull request, SonarCloud only is checking newly implemented code lines in the overview. This is used afterward to determine the state with the Quality Gates in place. If the coverage is below the threshold it will mark the pull request analysis as `failed`.

### Frontend
**tbd.**
