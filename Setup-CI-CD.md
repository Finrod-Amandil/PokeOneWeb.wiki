# PokeOneWeb.WebApp
### [Workflow PokeOneWebapp](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-webapp.yaml)

Triggers on push to development branch.

1. Checkout source
2. Scan Sonar
3. NPM install dependencies
4. NPM build
5. NPM test
6. Deployment to dev

### [Workflow PokeOneWebapp Pull Request](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-webapp-pr.yaml)

Triggers on pull request to master or development branch.

1. Checkout source
2. Scan Sonar
3. NPM install dependencies
4. NPM build
5. NPM test

# PokeOneWeb.Api
### [Workflow PokeOneApi](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-api.yaml)

Triggers on push to development branch.

1. Checkout source
2. Scan Sonar
3. Dotnet install dependencies
4. Dotnet build
5. Dotnet test
6. Deployment to dev

### [Workflow PokeOneApi Pull Request](https://github.com/Finrod-Amandil/PokeOneWeb/actions/workflows/pokeone-api-pr.yaml)

Triggers on pull request to master or development branch.

1. Checkout source
2. Scan Sonar
3. Dotnet install dependencies
4. Dotnet build
5. Dotnet test