Everything is set up now and we can start programming the first page. This will be a list view showing all existing Pokémon.

The list page should meet the following requirements:
* Should be placed in pages/list folder
* Should consist of the following files: pokemon-list.module.ts, pokemon-list.page.html, pokemon-list.page.ts and maybe pokemon-list.page.scss.
* The `SharedModule` from the shared folder can be used to cover some required imports which will be used multiple times throughout this tutorial. It is ready to use from [Step 2](02-Add-@prosoft-components-and-other-base-functionality) and does not need further adjustments. However, it will not contain every module required for this step.
* Should be accessible under [http://localhost:4600/](http://localhost:4600/)
* The route should not be lazy loaded.
* The page should display a list of Pokémon using the [ps-card](https://prosoft-edv.github.io/components/card) and [ps-table](https://prosoft-edv.github.io/components/table) components.
* The table should display the following columns:

| Column name     | Type | Mandatory | Sortable | Info |
| --------------- | ---- | --------- | -------- | ---- |
| Id              | text | -         | X        |      |
| Name            | text | X         | X        |      |
| Sprite          | img  | -         | -        | Sprite url: `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/<pokemon_id>.png` |
| Pokémon-Api-Url | text | -         | X        |      |

* `httpGetPokemonList(...)` from the shared/http folder and the corresponding dtos should be used to load the data.
* Both 'server' and 'client' mode should be tried. Client is the more fitting solution though as the underlying api does not provide server side filtering/sorting. The datasource with server mode is therefore only configured for learning purposes and will not be used going forward.

In the end your solution should look similar to our provided example in [this commit](https://github.com/prosoft-edv/newcomer-experience/commit/c6860b1a78a8251d79d4ee725fd6358f79d38e92).

This concludes the creation of the list page. The tutorial continues with [Step 4](04-Add-a-Pokémon-edit-page)

### Further Information

<details>
  <summary>Why should I use ps-table instead of (mat-)table?</summary>
  The ps-table provides built in pagination, filtering, sorting, error handling, a loading indicator and many more features, some of which will be used in later steps. You have to build all of this yourself with the other options.
</details>

<details>
  <summary>Why should I use ps-card instead of mat-card?</summary>
  Depends on your solution. ps-card follows our companies current styling guidelines. If your project differs from it you may be better of using mat-card, maybe in combination with ps-header or something else entirely.
</details>

<details>
  <summary>Why do I not lazy load the list?</summary>
  This page is mainly not lazy loaded to show how it is done without it (lazy loading is shown in the next step). Another reason is that the list serves as the landing page and is loaded anyway in most cases. Usually, a bigger project uses a mix of both.
</details>

<details>
  <summary>Why do I name my component page?</summary>
  We suggest you name everything 'page' that is directly used in the route definition. Dialogs should be named 'dialog'. All other components are named 'component'. This creates a clear distinction between component types by just reading its name and makes it clear where you can use route information (pages), dialog data (dialogs) or inputs/outputs (components).
</details>

<details>
  <summary>Why does the list page need its own module?</summary>
  If you capsule every component into its own module you can properly separate the imported modules to where they are required. This reduces clustering in modules, increases maintainability and may also benefit tree shaking in combination with lazy loading.
</details>