# Overview
The sole purpose of the fontent unit testing is to test all classes which contain logic.

# Naming Convention
For each component or service, there is a separate test component or service. For each Typescript-File a new testfile with the name *componentname.**spec**.ts* gets created in the same folder. For example [pokemon-detail.component.ts](https://github.com/Finrod-Amandil/PokeOneWeb/blob/feature/POK-16-frontend-testing/PokeOneWeb/Frontend/pokeoneweb/src/app/pages/pokemon-detail/pokemon-detail.component.ts) and [pokemon-detail.component.spec.ts](https://github.com/Finrod-Amandil/PokeOneWeb/blob/feature/POK-16-frontend-testing/PokeOneWeb/Frontend/pokeoneweb/src/app/pages/pokemon-detail/pokemon-detail.component.spec.ts)

# Frameworks
We use the frameworks that are listed afterwards to perform unit tests the best way possible.

## Jasmine
This is the standard framework to implement unit tests with Angular.

## Cypress
Cypress is a next generation front end testing tool built for the modern web. It allows UI-Testing and E2E-Testing.

# Test execution
## Jasmine
For test execution you can change into the directory */PokeOneWeb/Frontend/pokeoneweb/* and execute the command `ng test`.

## Cypress
For test execution you can change into the directory */PokeOneWeb/Frontend/pokeoneweb/* either by using `ng e2e` or by first starting the frontent with `ng serve` and after `npx cypress run` to run it non-interactive or `npx cypress open` to run it interactive.

# Code Coverage
Code coverage is the percentage of code which is covered by automated tests. In our case, we use Karma Coverage to see the code coverage in the frontend. To see our coverage, run:
`ng test --no-watch --code-coverage`
This creates a folder in the root folder called "coverage" in wich we find an "index.html". Open the file to get an overview of our code coverage.