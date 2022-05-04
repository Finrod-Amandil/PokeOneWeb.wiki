# Deployment environments
The application PokeoneWeb is intended to be released on the following environments:

## Local (localhost)
The local deployment runs on the machines of the developers. It is intended for running and verifying the code written when it is still in a work-in-progress state.

## Dev (dev.pokeone.guide)
The dev environment is only visited by developers. Every time a new feature is finished and it is being merged into the development branch, that state of the application is automatically deployed to the dev environment. The dev environment serves the developers to verify that the application works under the same conditions as the productive environment.

## Stage (stage.pokeone.guide)
The stage environment is used to present a new version of the application to the guide editors and testers before deploying it to production. The stage environment is deployed to from release branches which hold release candidates. The deployment needs to be triggered / permitted manually.

## Prod (pokeone.guide)
The prod environment holds the version of the application which is currently in use by the actual users of the application. It is only deployed to from the master branch and upon manual trigger.

## Versioning
On all environments (except local) a version is displayed in the user interface which allows developers to determine the version of the code that is currently running. The is structure of the version number is shown in the table below:
| Github Actions Run Number | Separator | Github Actions Run Attempt | Separator | Date (Format: YYYY-MM-DD) |
|---------------------------|-----------|----------------------------|-----------|---------------------------|
|            1              |     .     |              1             |     .     |        1970-01-01         |