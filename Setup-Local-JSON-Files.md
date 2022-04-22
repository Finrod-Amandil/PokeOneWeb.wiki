# Setup Local JSON-Files
As a frontend developer it is way easier to just work with local JSON-Files instead building creating databases and Backend-APIs. For the frontend-developer-Setup the following steps need to be done.

## Create resource-Directory in assets
In the folder PokeOneWeb\PokeOneWeb\Frontend\pokeoneweb\src\assets a new directory with the name resources. Then either execute DataSync-Service and copy the files from PokeOneWeb\resources to the new directory or download the newest generated resource-Files from PokeOneWeb Google-Drive and copy them to the new directory.

## Adjust environment
Adjust the File _PokeOneWeb\PokeOneWeb\Frontend\pokeoneweb\src\environments\environment.ts_ as following or merge the current develop branch into your feature branch:
```
export const environment = {
    production: false,
    baseUrl: 'http://localhost:4200/assets/resources'
};
```
