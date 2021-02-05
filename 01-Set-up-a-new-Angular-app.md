This is the first step in our newcomer experience and covers the creation of a clean Angular app. <br/>
If you are completely new to Angular we recommend doing the [Tour of Heroes - Tutorial](https://angular.io/tutorial) first.

This project currently starts out on Angular version 10.2. You require angular/cli 10.2 to continue this Step.<br/>
Therefore, run `npm install -g @angular/cli@10.2` in a console of your choosing.

### Task 1: Create a new Angular app called 'newcomer-experience' on Angular version 10.2.X using scss as default style sheet type and strict mode.

Run `ng new newcomer-experience --strict --style=scss` from a console of your choosing inside your workspace directory.<br/>
This creates a directory 'newcomer-experience' containing the clean Angular app including a demo page.<br/>
`--strict` enables stricter typescript type checking to prevent unclean coding habits.<br/>
`--style=scss` makes .scss style sheets the default for generated code.<br/>
If you want to see what the command would generate add `--dry-run`.

To check if everything worked out as intended run `npm start` and open [http://localhost:4200](http://localhost:4200) in your browser.<br/>

This should result in the changes provided in [this commit](https://github.com/prosoft-edv/newcomer-experience/commit/dd5774e00d6b0c9ba9131f81d56e04e2dbbfaf90)

### Task 2: Add Angular Material version 10.2.X with indigo-pink theme, global Angular Material typography and browser animations enabled.

Run `ng add @angular/material@10.2`.<br/>
Select theme 'inidgo-pink'. You could use any other theme or even create your own but we suggest this one as we designed this project using this theme.<br/>
Activate global Angular Material typography. Activates typography used by Angular material for the entire solution. Can be customized later.<br/>
Activate browser animations. 'Cause its fancy if stuff moves.

You should not use `npm install @angular/material@10.2` as it does not execute installation schematics. Even packages without installation schematics can be installed using `ng add` so this should be the go to way for all package installations required at runtime ("dependencies").

This should result in the changes provided in [this commit](https://github.com/prosoft-edv/newcomer-experience/commit/8dfac7ad598e2fd41a630dc0ad14d03e3441c058)

This completes Step 1. Continue with [Step 2](../02-Add-@prosoft-components-and-other-base-functionality).