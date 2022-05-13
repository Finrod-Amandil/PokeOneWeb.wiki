# PokeOneWeb.WebApp

### [Workflow PokeOneWebapp](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-webapp.yaml)

Triggers on push to development branch.

1. Checkout source
2. [Scan Sonar](/Finrod-Amandil/PokeOneWeb/wiki/Setup-Static-Code-Analysis)
3. NPM install dependencies
4. NPM build
5. NPM test
6. Cypress UI-Test
7. Deployment to dev

### [Workflow PokeOneWebapp Pull Request](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-webapp-pr.yaml)

Triggers on pull request to master or development branch.

1. Checkout source
2. [Scan Sonar](/Finrod-Amandil/PokeOneWeb/wiki/Setup-Static-Code-Analysis)
3. NPM install dependencies
4. NPM build
5. NPM test
6. Cypress UI-Test

### [Workflow Release Staging Environment](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/release-stage.yaml)

Only gets triggered on demand by a developer.

1. Checkout source
2. [Scan Sonar](/Finrod-Amandil/PokeOneWeb/wiki/Setup-Static-Code-Analysis)
3. NPM install dependencies
4. NPM build
5. NPM test
6. Cypress UI-Test
7. Deployment to stage

# PokeOneWeb.Api

### [Workflow PokeOneApi](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-api.yaml)

Triggers on push to development branch.

1. Checkout source
2. [Scan Sonar](/Finrod-Amandil/PokeOneWeb/wiki/Setup-Static-Code-Analysis)
3. Dotnet install dependencies
4. Dotnet build
5. Dotnet test
6. Deployment to dev

### [Workflow PokeOneApi Pull Request](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-api-pr.yaml)

Triggers on pull request to master or development branch.

1. Checkout source
2. [Scan Sonar](/Finrod-Amandil/PokeOneWeb/wiki/Setup-Static-Code-Analysis)
3. Dotnet install dependencies
4. Dotnet build
5. Dotnet test
