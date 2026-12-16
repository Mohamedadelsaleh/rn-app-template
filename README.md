# RN app template

**Board:** https://github.com/users/Mohamedadelsaleh/projects/2

The starting point for every React Native app on this account: Expo SDK 58, React Native 0.88,
TypeScript strict, React Navigation, three environments, and a GitHub Actions pipeline that turns
a push to `main` into an installable APK on a Release.

## Use it

1. Create a new repo from this one (Use this template), or copy the files.
2. Change `name`, `slug` and `android.package` in `app.json`.
3. Create the board and labels: see `docs/PROCESS.md`.
4. Create `develop` and `staging` branches, keep `main` protected.
5. First push to `main` produces `app.apk` on the Releases page. Install it on a phone.

## What is in the box

- `src/App.tsx`: navigation shell.
- `src/screens/`: screens, one file each.
- `src/lib/`: types and helpers.
- `.github/workflows/ci.yml`: typecheck plus a debug APK on every pull request.
- `.github/workflows/release.yml`: release APK on every push to `main`.
- `docs/PROCESS.md`: board columns, ticket shape, branch and promotion rules, what staging means.
