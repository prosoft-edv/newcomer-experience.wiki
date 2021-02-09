**--> ATTENTION: This commit changes the port from 4200 to 4600 to not interfere with other projects! <--**

After setting up a new Angular project in Step 1, this chapter will add [@prosoft/components](https://github.com/prosoft-edv/components), the services required to make them work and other basic functionality required for the upcoming steps such as http functions and dtos.

If you are a beginner with either Angular or @prosoft/components you can check out [this commit](https://github.com/prosoft-edv/newcomer-experience/commit/15a11823c610992ae3cccf01d608b95a4f2fb571) and skip the explanations for what is happening in this step, directly continuing with [Step 3](03-Add-a-Pokémon-list-view). You can come back here later to see how the magic works and even try to implement it yourself.

### HTTP functions and DTOs
This project uses the [PokéAPI](https://pokeapi.co/) data. 
| function name      | description |
| ------------------ | ----------- |
| httpDeletePokemon  | Returns an error after one second as the PokéAPI does not support delete. |
| httpGetPokemonList | Returns a list of Pokémon names along with their id and detail URL. |
| httpGetPokemon     | Returns the details of a single Pokémon |
| httpSavePokemon    | Returns an error if the name of the Pokémon is MissingNo. Succeeds after 1.5 seconds otherwise. Does not really save anything as the PokéAPI does not support updates. |

The corresponding DTOs are only partially implemented. Only the values used by this demo are included.

The HTTP calls are implemented as functions to optimize tree shaking and lazy loading. If you want to run common code for every call, for example to add headers, you should use interceptors.

### SharedModule
The SharedModule is a central spot to manage imports/exports of modules used by multiple other modules in your project.
You should be careful with the addition of new modules as they will not be lazy loaded and can't be removed by tree shaking.
The SharedModule can be imported in most other modules in your app to reduce import boiler plate (as long as it does not create circular dependencies).

Modules, that are not used by the SharedModule itself but only by the importing modules can just be added to the exports without importing them.

### PsTableSettingsService
The implementation of this service is optional. It is only required if you want to allow the user to use settings for the table.

This requires the following changes/implementations:

* `this.settingsEnabled = true;` must be added to the constructor.
* `getStream(tableId: string, onlySaved: boolean): Observable<IPsTableSetting>` to get the settings for the table with the given id. If onlySaved is true, then only the saved settings should be returned. Otherwise the result can be a combination of saved and default settings.
* `save(tableId: string, settings: IPsTableSetting): Observable<void>` to save the settings for then table with the given id.
* Add `{ provide: PsTableSettingsService, useClass: <YOUR_SERVICE_NAME> }` to the providers in your app module to use your implementation of the service.

The provided `DemoTableSettingsService` saves the settings in memory, so they are lost on reload. It also changes the default page size to 25. This implementations is just used for demo purposes. It is not recommended to do it this way in production. Possible solutions would be to store the settings in an [IndexedDB](https://developer.mozilla.org/de/docs/Web/API/IndexedDB_API) or in a server side database.

### PsFormService
--ps-error

### IPsFormDataSource

### IPsDialogWrapperDataSource

### PsIntlService

### Further information

<details>
  <summary>Why should I use ChangeDetectionStrategy.OnPush?</summary>

</details>

<details>
  <summary>Why these RouterModule settings?</summary>

</details>
