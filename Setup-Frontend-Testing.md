# Overview
The sole purpose of the fontent unit testing is to test all classes which contain logic.

# Naming Convention
For each component or service, there is a separate test component or service. For each Typescript-File a new testfile with the name *componentname.**spec**.ts* gets created in the same folder. For example [pokemon-detail.component.ts](https://github.com/Finrod-Amandil/PokeOneWeb/blob/feature/POK-16-frontend-testing/PokeOneWeb/Frontend/pokeoneweb/src/app/pages/pokemon-detail/pokemon-detail.component.ts) and [pokemon-detail.component.spec.ts](https://github.com/Finrod-Amandil/PokeOneWeb/blob/feature/POK-16-frontend-testing/PokeOneWeb/Frontend/pokeoneweb/src/app/pages/pokemon-detail/pokemon-detail.component.spec.ts)

# Frameworks
We use the frameworks that are listed afterwards to perform unit tests the best way possible.

## Jasmine
This is the standard framework to implement unit tests with Angular.

# Test execcution
For test execution you can change into the directory */PokeOneWeb/Frontend/pokeoneweb/* and execute the following command:
`ng test`