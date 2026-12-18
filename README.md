# FlashCardMultiple

FlashCardMultiple is an application for building flash cards that hold **multiple cards under a single topic**. Instead of one question and one answer, each topic carries up to three related cards that you study together. That makes it useful for:

- learning several languages at the same time (one topic, one card per language);
- studying multiple terms for the same concept;
- multiple-choice style items, where one prompt has several possible responses;
- anything where several associated combinations are easier to learn side by side.

This application is an experiment in AI-assisted development. I built it with Claude Code to see where it helps and where it fails, so it is still under development and may change.

> **Status:** This project is under active development and is not a finished product. Features and behavior may change. See the SPEC.md file to view the specs this application was designed from.

This is the Angular front end. It talks to the companion ASP.NET Core API in `flash-cards-multiple-api`, whose `USER-GUIDE.md` explains how to use the UI.

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 22.1.8.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.
