# Executive Steering Cockpit

Six interactive steering dimensions with Expand-only drill-down, hover previews and illustrative data. Team Performance includes use-case and sprint filters, PI aggregate KPIs and dynamic bar colors.

## Run locally

```sh
cd frontend
npm install
npm run dev
```

## Deploy

Push the project contents to the main branch and configure GitHub Pages to use GitHub Actions. The included workflow builds and deploys frontend/dist.

The existing Spring Boot backend is retained for future integration; the cockpit currently uses illustrative frontend data, not live Jira. The frontend uses the supplied HTML prototype's DOM-based implementation inside the existing Vite project.
