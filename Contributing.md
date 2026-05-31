## Getting started

How to clone and run this project locally.

```bash
git clone <repo-url>
cd project-hub
npm install
# Copy or create .env from the example below
cp .env.example .env || true
```

### Run locally

- Development (auto-restarts):

```bash
npm run dev
```

- Production:

```bash
npm start
```

### Using Docker

Docker Compose (development):

```bash
docker-compose -f docker-compose.dev.yml up --build -d
```


## Environment variables

| Variable | Description |
|---|---|
| `DB_CONNECTION_STRING` | MongoDB connection string used by Mongoose (e.g. `mongodb://localhost:27017/webshop`) |
| `SESSION_NAME` | Name for the session cookie (e.g. `sid`) |
| `SESSION_SECRET` | Session secret used to sign cookies (set to a strong random value) |
| `BASE_URL` | Base URL for the app (defaults to `/`) |
| `PORT` | Port the server listens on (e.g. `3000`) |
| `ADMIN_EMAIL` | Email used for the admin panel, will auto create an account with these details |
| `ADMIN_PASSWORD` | Password used for the admin panel |

## Folder structure

```
/
├── src/        # application source (Express app, routes, controllers, views)
├── public/     # static assets (JS, CSS, images)
├── tests/      # Playwright test files
└── docker-compose*.yml
```

## Coding style

*What conventions are you following? Link to a style guide if there is one.*

- Language/framework style guide: JavaScript/Node.js following the [Linnaeus University (LNU) style guide](https://www.npmjs.com/package/@lnu/eslint-config).
- Linting tool: ESLint
- Formatting tool: ESLint (npm run lint:fix) for Javascript and EJS Beautify for the ejs components.

## Branching

No current branching is being done. Will be added when projects move publicly to github.

## Commit messages

Short and descriptive:

```
Add login form
Fix broken redirect on logout
```

## Before commits

Before make a commit to main:
- [ ] Code works locally
- [ ] Tests pass
- [ ] No `.env` or secrets committed

Run the Playwright test suite with:

```bash
npx playwright test

or

npx playwright test --ui
```

## Time tracking

Every issue should have an estimate and logged time. Use quick actions in issue comments:

```
/estimate 2h
```
```
Implemented the login form, took longer due to validation edge cases.
/spend 3h
```

## Versioning - TODO

No current versioning is being done. Will be added when projects move publicly to github.
