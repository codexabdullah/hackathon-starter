# AI Coding Assistant Rules (`AGENTS.md`)

This repository is a Node.js/Express boilerplate configured with a specific layout. AI agents (such as Cursor, GitHub Copilot, or Claude) must strictly follow these constraints and architectural patterns when refactoring, expanding, or trimming the codebase.

## 1. System Architecture & Constraints
- **Runtime Env:** Node.js native environment configuration. Uses native `process.loadEnvFile` for handling configurations. Do NOT install or require external environment packages like `dotenv`.
- **Framework Pattern:** Express.js utilizing standard Model-View-Controller (MVC) architecture.
- **View Engine:** Pug template engine (`views/` folder).
- **Database Layer:** MongoDB interacting via Mongoose schemas (`models/` folder).

## 2. Protected Core Features (DO NOT ALTER)
The following components constitute the absolute core baseline of the boilerplate, verified by strict unit testing. Do not modify or remove these files unless explicitly instructed by the user:
- **User Core:** `controllers/user.js`, `models/User.js`, and `test/user.test.js`
- **Authentication Strategies:** Passport middleware logic found in `config/passport.js` and tested via `test/passport.js`.
- **Base Routing & Feedback:** Application structure paths in `app.js` verified by `test/app.test.js`, and the contact form system (`controllers/contact.js`, `test/contact.test.js`).

## 3. Instruction Subset for Code Pruning / Project Trimming
When requested by a developer to "trim down", "clean up", or "remove unused integrations" (e.g., removing third-party API configurations like Twilio, Stripe, Giphy, NYT, Lob, or Chart integrations), you must execute a clean removal across these exact layers:

1. **Routes & Entry Point:** Locate and safely delete the specific API/feature routes, route-handling middlewares, and controller initializations inside `app.js`.
2. **Controllers:** Delete the corresponding logic file located in the `controllers/` directory.
3. **Views:** Permanently drop the related `.pug` template view files from the `views/api/` folder.
4. **End-to-End Tests:** Cleanly remove the integration's automated testing workflows inside the `test/e2e/` or `test/e2e-nokey/` directory to ensure the continuous integration (CI) pipeline remains stable.