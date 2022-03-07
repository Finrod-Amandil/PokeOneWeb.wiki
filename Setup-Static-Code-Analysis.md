# Overview
We use [SonarCloud](https://sonarcloud.io/organizations/poke-one-web/projects) to automatically analyze our code-base to ensure a certain amount of code quality. For both parts of the project (Backend and Frontend) there is a separate project on SonarCloud. The usage of SonarCloud is free and the projects are publicly available.

## Quality Gates
To ensure a certain amount of quality we use the so-called Quality Gates which are in place to gatekeep new code in pull requests. With this, we want to guarantee that the new code that is not on the master branch is in a satisfying state concerning quality. Our Quality Gates specifications can be found [here](https://sonarcloud.io/organizations/poke-one-web/quality_gates/show/9).

## SonarCloud Tokens
The access-tokens to the SonarCloud projects are stored as Github repository secrets with the names `SONAR_TOKEN_API` and `SONAR_TOKEN_WEBAPP`. Through this the 

## Automation
We implemented the necessary steps in our [Github Actions](https://github.com/Finrod-Amandil/PokeOneWeb/tree/master/.github/workflows) to continuously ensure our code quality. The code will be analyzed on every execution of one of those actions.