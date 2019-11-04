# lantern-front-end

## Directions for Running
*  Running the front-end by itself requires using the angular-cli
   *  This requires having Node 8.9+ and Yarn 1.10.1+, so you'll have to install those first if you don't have them already
   *  You can install it with the command `yarn install -g @angular/cli` which will install it globally on your computer
   *  For more information, [view the Angular CLI Readme](https://github.com/angular/angular-cli/blob/master/packages/angular/cli/README.md)
*  From the root of the project, where this file is located, run `yarn install`
   *  This installs all of the node modules needed based on the package.json
*  Now you can run `ng serve`, and the default project should appear at `http://localhost:4200/`

## MITRE Specific Issues
If you're having issues with set up, especially with e2e testing, go [here](https://gitlab.mitre.org/lantern/nms-backend/wikis/Angular-Set-Up-and-Running).

## DEFAULT ANGULAR README BELOW

This project was generated with [Angular CLI](https://github.com/angular/angular-cli) version 8.3.4.

## Development server

Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The app will automatically reload if you change any of the source files.

## Code scaffolding

Run `ng generate component component-name` to generate a new component. You can also use `ng generate directive|pipe|service|class|guard|interface|enum|module`.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory. Use the `--prod` flag for a production build.

If you want to test the production build while we don't yet have a real back-end server, you can install [lite-server](https://github.com/johnpapa/lite-server) globally and run `lite-server --baseDir="dist/lantern-app"` after running the above command.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io). To check code coverage, you can run `ng test --codeCoverage=true`

## Running end-to-end tests

Run `yarn run e2e` or `ng e2e --webdriver-update false` to execute the end-to-end tests via [Protractor](http://www.protractortest.org/).

## Further help

To get more help on the Angular CLI use `ng help` or go check out the [Angular CLI README](https://github.com/angular/angular-cli/blob/master/README.md).