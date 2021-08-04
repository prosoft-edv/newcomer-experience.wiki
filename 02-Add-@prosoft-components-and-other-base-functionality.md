**&#x1F534; ATTENTION: This commit changes the port from 4200 to 4600 to not interfere with other projects! &#x1F534;**

After setting up a new Angular project in Step 1, this chapter will add [@prosoft/components](https://github.com/prosoft-edv/components), the services required to make them work and other basic functionality required for the upcoming steps such as http functions and dtos.

If you are a beginner with either Angular or @prosoft/components you can check out [this commit](https://github.com/prosoft-edv/newcomer-experience/commit/6dd76c327363d9cbf8d42706478b7c512f13814a) (don't forget to run `npm install` afterwards) and skip the explanations for what is happening in this step, directly continuing with [Step 3](03-Add-a-Pokémon-list-view). You can come back here later to see how the magic works and even try to implement it yourself.

### Required Packages
* [ngx-mat-select-search](https://github.com/bithost-gmbh/ngx-mat-select-search) is a peer dependency of [ps-select](https://prosoft-edv.github.io/components/select). We currently recommend avoiding version 3.1.0 or greater as it creates a breaking change for our control. (As of 12 Feb. 2021)

### HTTP functions and DTOs
This project uses the [PokéAPI](https://pokeapi.co/) data. 
| function name      | description |
| ------------------ | ----------- |
| httpDeletePokemon  | Returns an error after one second as the PokéAPI does not support delete. |
| httpGetPokemonList | Returns a list of Pokémon names along with their id and detail URL. |
| httpGetTypeList    | Returns a list of Pokémon types along with their id and detail URL. |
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
The implementation of this service is optional. It is only required if you want to allow the user to use settings for the [ps-table](https://prosoft-edv.github.io/components/table).

This requires the following changes/implementations:

* `this.settingsEnabled = true;` must be added to the constructor.
* `getStream(tableId: string, onlySaved: boolean): Observable<IPsTableSetting>` to get the settings for the table with the given id. If onlySaved is true, then only the saved settings should be returned. Otherwise the result can be a combination of saved and default settings.
* `save(tableId: string, settings: IPsTableSetting): Observable<void>` to save the settings for then table with the given id.
* Add `{ provide: PsTableSettingsService, useClass: <YOUR_SERVICE_NAME> }` to the providers in your app module to use your implementation of the service.

The provided `DemoTableSettingsService` saves the settings in memory, so they are lost on reload. It also changes the default page size to 25. This implementations is just used for demo purposes. It is not recommended to do it this way in production. Possible solutions would be to store the settings in an [IndexedDB](https://developer.mozilla.org/de/docs/Web/API/IndexedDB_API) or in a server side database.

### PsIntlService
This service is required if you want to use [ps-table](https://prosoft-edv.github.io/components/table).

This requires the following changes/implementations:
* `intlChanged$: Subject<void>` should emit when the label definitions change.
* `get(intlKey: PsIntlKeys): IPsSavebarIntlTexts | IPsTableIntlTexts` return the label definitions for the provided key.
* `merge<T extends {}>(intl1: T, overrides: Partial<T>): T` combines the definitions of intl1 with the overrides into a new object. Keeps the values of intl1 where no override value is provided.

[@prosoft/components](https://github.com/prosoft-edv/components) provides a default implementation `PsIntlServiceEn` which is used for this project. You need to implement your own version for other languages or if you need other labels.

### PsFormService
This service is required if you want to use [ps-form](https://prosoft-edv.github.io/components/form), [ps-form-field](https://prosoft-edv.github.io/components/form-field) and/or [ps-form-errors](https://prosoft-edv.github.io/components/form-errors).

This requires the following changes/implementations:
* `tryDetectRequired: boolean`: If true, tries to set the required property of inputs depending on the controls validators.
* `getControlType(control: any): string | null` to get the type of the control (e.g. 'mat-checkbox'). Is used to apply styling to the form-field surrounding the control depending on its type.
* `getControlErrors(control: FormControl): Observable<IPsFormError[]>` to map control validator errors to IPsFormError used to display them. Used by [ps-form-field](https://prosoft-edv.github.io/components/form-field) to show control specific errors.
* `getFormErrors(form: FormGroup, includeControls: boolean): Observable<IPsFormError[]>` to map form (and optionally control) validator errors to IPsFormError used to display them. Used by [ps-form](https://prosoft-edv.github.io/components/form) and [ps-form-errors](https://prosoft-edv.github.io/components/form-errors) to show the mapped errors.
* `getLabel(formControl: FormControl): Observable<string> | null` is used to handle generic label creation. If this returns a string it will be used as the controls label as long as you do not provide one explicitly.
* Add `{ provide: PsFormService, useClass: <YOUR_SERVICE_NAME> }` to the providers in your app module to use your implementation of the service.

The `BasePsFormService` provides you with a default implementation handling `getControlType`, `getControlErrors` and `getFormErrors` internally.

* It requires you to implement `mapDataToError(errorData: IPsFormErrorData[]): Observable<IPsFormError[]>` to map the gathered form/control validator error information into readable errors.
* You can also implement `filterErrors(errorData: IPsFormErrorData[], includeControls: boolean, source: 'form' | 'control'): Observable<IPsFormErrorData[]>` to provide a filter for which errors you want to display.


The provided `DemoFormService` sums up required validation errors as one form error and contains error messages for the Validators provided by Angular.

To colorize your errors you need to set the css variable `--ps-error` and optionally `--ps-error-contrast`. (e.g. add `--ps-error: red;` to the body style in the `styles.scss`)

### PsSelectService
This service is required if you want to use [ps-select](https://prosoft-edv.github.io/components/select).

This requires the following changes/implementations:
* `createDataSource<T>(dataSource: PsSelectData<T>, control: AbstractControl | null): PsSelectDataSource<T>` allows modification/transformation of the data source provided to the [ps-select](https://prosoft-edv.github.io/components/select) and subsequently to this function as `dataSource` prior to its use. The provided control is only available if you use model or form control binding. It is not available for value binding.

[@prosoft/components](https://github.com/prosoft-edv/components) provides a default implementation `DefaultPsSelectService` which is used for this project. You need to implement your own version if you want to customize or extend the data source creation.


### IPsFormDataSource
Interface for a datasource used by the [ps-form](https://prosoft-edv.github.io/components/form).

It provides the following methods/properties:
* `form: FormGroup` is used to extract validation errors.
* `autocomplete: 'on' | 'off'` is used as value for the html form autocomplete attribute.
* `buttons: IPsButton[]` are definitions for the buttons shown in the save bar.
* `contentVisible: boolean` is a flag to decide whether the ng-content of the [ps-form](https://prosoft-edv.github.io/components/form) is displayed or not.
* `contentBlocked: boolean` is a flag to decide whether a loading spinner is displayed atop of the content.
* `exception: IPsException | null` is an exception which is displayed in a distinct error card below or instead of the content.
* `savebarMode: IPsSavebarMode` decides how the save bar relates to the form. Options are 'auto', 'sticky', 'fixed' and 'hide'.
* `connect(options: IPsFormDataSourceConnectOptions): Observable<void>` is called during the initialization of the [ps-form](https://prosoft-edv.github.io/components/form). The options can be used to scroll to an out of view error.
* `disconnect(): void` is called during the destruction of the [ps-form](https://prosoft-edv.github.io/components/form).

The provided `DemoFormDataSource` sets autocomplete to 'off' as autocomplete is only useful for form where a user enters his/her personal data. It automatically blocks the view during load/save and handles occurring errors. It additionally disables the form during load and patches it with the loaded data after completion. It provides three default buttons for save, save & close and cancel actions.

The datasource requires an options parameter for initialization with the following properties:
* `form: FormGroup` is the form which is edited
* `loadTrigger$?: Observable<TParams>` is an observable that decides when the data needs to be (re-)loaded (e.g. `route.paramsMap`).
* `loadFn?: (params: TParams | null) => Observable<TData>` is the function to load the form data.
* `saveFn: (data: TData, params: TParams | null) => Observable<TSaveResponse>` is the function to save the form data.
* `navigateFn?: (ctx: { close: boolean; save: false } | { close: boolean; save: true; savedData: TData; saveResponse: TSaveResponse; }) => void` allows handling of navigation after clicking the "Save & Close" or "Close" button.
* `btnConfigFn?: (btns: { save: IPsButton; saveAndClose: IPsButton; cancel: IPsButton; }) => void` allows modification of the three default buttons.

### IPsDialogWrapperDataSource
Interface for a datasource used by the [ps-dialog-wrapper](https://prosoft-edv.github.io/components/dialog-wrapper).

It provides the following methods/properties:
* `dialogTitle: string | null` is the text used as the title of the dialog.
* `buttons: IPsButton[]` are definitions for the buttons shown in the dialog actions.
* `contentVisible: boolean` is a flag to decide whether the ng-content of the [ps-dialog-wrapper](https://prosoft-edv.github.io/components/dialog-wrapper) is displayed or not.
* `contentBlocked: boolean` is a flag to decide whether a loading spinner is displayed atop of the content.
* `exception: IPsException | null` is an exception which is displayed left of the action buttons.
* `connect(): Observable<void>` is called during the initialization of the [ps-dialog-wrapper](https://prosoft-edv.github.io/components/dialog-wrapper).
* `disconnect(): void` is called during the destruction of the [ps-dialog-wrapper](https://prosoft-edv.github.io/components/dialog-wrapper).

The provided `DemoDialogWrapperDataSource` automatically blocks the view during load/actions and handles occurring errors. It provides two default buttons for cancel and ok actions. It closes the dialog if the ok actions is successful. It hides the ng-content if there are load errors.

The datasource requires an options parameter for initialization with the following properties:
* `dialogRef: MatDialogRef<unknown, DemoDialogWrapperDataOut<TDataOut>>` is the MatDialogRef of the dialog.
* `dialogTitle?: string` is the text used as the title of the dialog.
* `btnConfigFn?: (btns: { action: IPsButton; cancel: IPsButton; }) => void` allows modification of the two default buttons.
* `loadFn?: () => Observable<TDataIn>` is the function to load the dialog data.
* `actionFn: (data: TDataIn | null) => Observable<TDataOut>` is the function executed during the ok action.

### PsExceptionMessageExtractor
The implementation of this service is optional. It only required if you want to customize the error extraction process. The default implementation can handle errors provided as string or as a JavaScript Error. If you need to support anything else you should consider overriding this.

This requires the following changes/implementations:
* `extractErrorMessage(error: any): string` is used to convert any type of error into a user friendly message.
* Add `{ provide: PsExceptionMessageExtractor, useClass: <YOUR_SERVICE_NAME> }` to the providers in your app module to use your implementation of the service.

### Further information

<details>
  <summary>Why should I use ChangeDetectionStrategy.OnPush?</summary>
  It benefits the performance of change detection because the component only get re-rendered if an input changes or the change detection is triggered from inside the component (by either calling `markForCheck()` or a user event like clicking a button). <a href="https://medium.com/swlh/amazingly-simplified-angular-change-detection-explanation-feef61b85573" rel="noreferrer noopener">This article</a> provides a good overview over the different strategies.
</details>

<details>
  <summary>Why these RouterModule settings?</summary>
  paramsInheritanceStrategy: 'always', because it makes route params accessible to all child routes disregarding hierarchies.<br/>
  relativeLinkResolution: 'corrected', because it is the more logical behavior and it became the default behavior with Angular 11.<br/>
  scrollPositionRestoration: 'disabled', because it only works when pages do not shift layout after being initially accessed.
</details>
