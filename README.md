# ABJS Event Management UI

A React single-page interface prototype for browsing sample events. The app exposes home, login, events, event details, calendar, and create-event views through React Router. The screens are static mockups: there is no API, persistent event data, or working authentication and registration flow.

## Features in the current code

- Client-side routes for `/`, `/Login`, `/Events`, `/EventPage`, `/Calendar`, and `/CreateEvent`.
- Bootstrap-styled navigation, sample event cards, calendar entries, and form layouts.
- A fallback page for unknown routes.

The event cards and calendar entries are hard-coded placeholders. Login, register, and create buttons do not submit data. Some displayed image references point to developer-local Windows paths, so those images do not resolve on other machines.

```mermaid
flowchart LR
  Router --> Home[Home /]
  Router --> Login[Login /Login]
  Router --> Events[Events /Events]
  Router --> Details[Event details /EventPage]
  Router --> Calendar[Calendar /Calendar]
  Router --> Create[Create event /CreateEvent]
  Router --> Fallback[Unknown route / 404]
```

## Tech stack

- React 17 and Create React App (`react-scripts` 4)
- React Router DOM 5
- Bootstrap 5

## Project layout

```text
src/
  Components/   Shared navigation
  Pages/        Home, login, event list/details, calendar, create-event, 404
  Css/          Page stylesheets currently present in the repository
  App.js        Router and page wiring
  index.js      React entry point
```

## Prerequisites

- Node.js and npm

## Configuration

No app-specific environment variables are used. Create React App reads `PORT` if you want to change the development server port.

## Install and run

```sh
npm ci
npm start
```

Create React App uses port 3000 by default. To use another port in a POSIX shell:

```sh
PORT=3101 npm start
```

## Build and tests

```sh
npm run build
npm test -- --watchAll=false
```

`npm test` is the Create React App/Jest test runner. The checked-in starter test still expects the default “learn react” text, which this app does not render, so it is currently stale and expected to fail.

## Current repository note

The current source imports `src/Css/Home.css` and `src/Css/Events.css`, but neither file is present in the repository. As checked, this prevents the app from compiling until those missing stylesheets are supplied or the imports are corrected. This README documents the routes and commands defined by the checked-in source; it does not imply that the current checkout starts successfully.

## License

GNU General Public License version 3. See [`license`](license).
