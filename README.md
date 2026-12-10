# Login Form — End-to-End Testing

A React + Vite login-form project configured with Cypress for browser-based end-to-end testing.

## Tech stack

- React
- Vite
- Cypress
- JavaScript

## Scripts

```bash
npm install
npm run dev
```

Run Cypress in interactive mode:

```bash
npm run cy:open
```

Run Cypress headlessly:

```bash
npm run cy:run
```

Run the configured end-to-end workflow (starts the dev server and then runs Cypress):

```bash
npm run test:e2e
```

Create a production build:

```bash
npm run build
```

## Notes

- This repository demonstrates a frontend testing setup; review the Cypress specs and test results before claiming specific test coverage.
- Do not commit credentials, real user data, or environment-specific secrets.
