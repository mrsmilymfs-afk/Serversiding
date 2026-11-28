# Roblox Server Console — portable desktop build project

This project builds:
- Windows x64 portable `.exe` (no installer)
- macOS universal `.dmg` (unsigned)

The desktop app is a wrapper around the browser dashboard. It does not inject into Roblox Player, bypass Roblox security, or create server access by itself. The dashboard still requires the relay and the authorized server bridge described in the earlier Roblox Server Executor project. That bridge must be installed in your own experience and published before live server commands can work.

## Build both apps without using Terminal on your library computer

This project includes GitHub Actions to build on GitHub's hosted Windows and macOS machines.

1. Sign in to GitHub and create a new empty repository.
2. Upload the contents of this folder to the repository using GitHub's website (Add file → Upload files). Include the `.github/workflows/build.yml` file. If GitHub's web uploader hides `.github`, create the workflow file through Add file → Create new file and name it `.github/workflows/build.yml`, then paste its contents from this project.
3. Open the repository's **Actions** tab.
4. If prompted, enable workflows.
5. Select **Build portable desktop apps** in the left sidebar.
6. Click **Run workflow**.
7. Wait for both jobs to finish.
8. Open the completed workflow run. At the bottom, download both artifacts:
   - `Roblox-Server-Console-Windows`
   - `Roblox-Server-Console-macOS`

The Windows artifact contains a portable EXE. The macOS artifact contains an unsigned DMG. No administrator access is needed to build on your own computer because GitHub does the build remotely.

## First launch

- Windows: download and extract the artifact ZIP, then double-click the `.exe`. Windows SmartScreen may show a warning because the app is unsigned; only run builds from your own repository.
- macOS: open the DMG and drag the app to a folder you can write to. Because it is unsigned, macOS Gatekeeper may block it. A signed/notarized app requires an Apple Developer account and signing/notarization process; do not bypass security prompts on a managed/library computer.

## Important Roblox limitation

The app opens the dashboard only. It cannot attach to or execute code in the Roblox Player process. For legitimate server-side execution in your own experience, a server bridge must already be included in the published game. If Roblox Studio cannot currently open the place, this app cannot add that bridge from the Player app.
