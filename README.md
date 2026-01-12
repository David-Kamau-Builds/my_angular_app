# Google-Inspired Landing Page (FirstProject)

This project is a responsive, feature-rich recreation of the Google homepage, built using **Angular**. It demonstrates modern web development practices, including CSS variables for theming, responsive Flexbox layouts, and interactive JavaScript functionality.

## Features

*   **Authentic UI**: Replicates Google's design using `Roboto` font, Material Icons, and precise spacing.
*   **Dark Mode**: Fully functional toggle that switches CSS variables for a dark theme.
*   **Interactive Search**:
    *   Redirects queries to the real Google Search.
    *   **"I'm Feeling Lucky"** button redirects to Google Doodles.
    *   **Voice Search**: Implements `webkitSpeechRecognition` to simulate voice input.
    *   **Autocomplete**: Simulates search suggestions as you type.
*   **Dynamic Content**:
    *   **Location**: Automatically detects and displays the user's country using the `ipapi.co` API.
    *   **Avatar**: Dynamically generates the user's initial.
*   **Apps Menu**: A custom dropdown menu linking to various Google services.
*   **Accessibility**: Includes keyboard navigation support and ARIA labels.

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
