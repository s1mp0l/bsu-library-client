# bsu-library-client

Web client of an electronic library catalogue for Belarusian State University (BSU): browse books by category, search and sort, open book pages with details, images and reviews, sign in and view a profile.

> Backend: [bsu-library-server](https://github.com/s1mp0l/bsu-library-server) (Express + PostgreSQL). Russian description: [docs/README.ru.md](docs/README.ru.md).

## Features

- Main page with sliders / parallax and top-rated books
- Catalogue by category (`/books/:category`) with search, sorting and list/tile view toggle
- Book details page, registration and login, user profile
- Terms of use and contract pages
- Cypress e2e tests, ESLint / Prettier / Stylelint with lint-staged

## Tech stack

React 18 · TypeScript / JavaScript · Redux Toolkit · React Router 6 · react-bootstrap · Swiper · axios · react-admin · Create React App · Cypress

## Status

Working prototype (built on a Clevertec Frontend Lab template). No hosted demo.

## Run locally

1. Start [bsu-library-server](https://github.com/s1mp0l/bsu-library-server) on `localhost:5000` (the API URL is hardcoded in `src/const.ts`, `src/api/http.ts`, `src/api/books-api.ts`).
2. Then:

```bash
npm install
npm start          # http://localhost:3000
npm run build      # production build
npm run e2e:run    # Cypress tests (needs the app on :3000)
```
