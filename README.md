# Todo App

This repository contains a simple cross‑platform **todo list application** built with **React Native** and **Expo**. Data is stored in a [Convex](https://convex.dev) backend where users can add, complete, and delete todos. The app supports theming and includes a settings screen with a "Danger Zone" that resets the entire database.

> 🚧 This project is private (`"private": true` in `package.json`) and intended for learning or as a starter template. You can publish it on GitHub after cleaning up sensitive information.

---

## 🚀 Features

- Add, edit, and delete todo items
- Mark todos as completed with progress statistics
- Dark/light theme support via custom `useTheme` hook
- Persistent storage powered by [Convex](https://convex.dev), including a `clearAllTodos` mutation
- Settings screen with the ability to reset the app (deletes all todos)
- Web, iOS, and Android support via Expo

## 🛠️ Requirements

- Node.js 18+ (or the version Expo supports)
- npm, yarn, or pnpm
- [Expo CLI](https://docs.expo.dev/workflow/expo-cli/) (`npm install -g expo-cli`) is helpful but not required
- A Convex project with a deployment URL (see **Backend setup** below)

## 📁 Repository structure

```
app/                # Expo router pages and layouts
components/         # Reusable UI components
assets/             # Images and styles
hooks/              # Custom React hooks (e.g. theme)
convex/             # Backend schema, queries, mutations & generated types
.vscode/            # Recommended editor settings (ignored by Git)

.env.local          # Local environment variables (ignored by Git)
package.json        # npm scripts and dependencies
README.md           # You are here
```

## 🏁 Getting started (development)

1. **Clone the repo**

   ```bash
   git clone https://github.com/<your‑username>/todo_app.git
   cd todo_app
   ```

2. **Install dependencies**

   ```bash
   npm install
   # or yarn install
   # or pnpm install
   ```

3. **Configure environment**

   - Copy `.env.local.example` (not committed) to `.env.local`.
   - Set the following values:
     ```dotenv
     CONVEX_DEPLOYMENT=dev:<your‑deployment‑name>  # from convex dev dashboard
     EXPO_PUBLIC_CONVEX_URL=https://<your‑url>.convex.cloud
     EXPO_PUBLIC_CONVEX_SITE_URL=https://<your‑url>.convex.site
     ```
   - Never commit `.env.local`; it is already ignored in `.gitignore`.

4. **Start Convex dev environment (optional)**

   ```bash
   npx convex dev
   ```

   This will run a local backend. The `convex/todos.ts` file contains server-side logic such as `clearAllTodos`.

5. **Run the Expo app**

   ```bash
   npm start
   # or npx expo start
   ```

   Use the QR code or emulator/simulator links to open the app on Android, iOS, or web.

6. **Linting**

   ```bash
   npm run lint
   ```

## 🎯 Building & production

- **Create a production build (web)**
  ```bash
  expo build:web
  ```

- **Native builds** are handled by Expo's build service (EAS) or local `expo run:ios`/`expo run:android` after configuring native directories.

## 🧹 Cleaning up / resetting

- Start with a fresh app skeleton:
  ```bash
  npm run reset-project
  ```

- Clear all todos via the settings screen's "Reset App" button or run the Convex mutation manually:
  ```bash
  npx convex deploy  # regenerate _generated files if schema changed
  ```

## 📦 Committing guidelines

- A `package-lock.json` (or other lockfile) should be committed for reproducible installs.
- `convex/_generated/` contains auto‑generated backend types; commit or ignore based on your workflow. (It's currently tracked.)
- Ensure no `.env*` files or Expo credentials are checked in.
- The `.gitignore` already covers Metro, native builds, editor settings, OS artifacts, etc.
