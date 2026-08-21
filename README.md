# StitchMind Downloads

Public release downloads for StitchMind.

Release `v1.0.0` includes platform installers for:

- Windows: `StitchMindSetup-1.0.0.exe`
- macOS Apple Silicon: `StitchMind-1.0.0-mac-arm64.dmg`
- macOS Intel: `StitchMind-1.0.0-mac-x64.dmg`

Installer behavior:

- StitchMind provisions the Ollama local model runtime automatically.
- Windows downloads and extracts the Ollama runtime during setup instead of requiring a manual Ollama install.
- macOS includes the Ollama CLI runtime in the app bundle.
- The app keeps using the Ollama API at `127.0.0.1:11434` and model `llama3.2`.
- If the model is not already present, setup/first launch downloads it into the user's StitchMind app data folder.
- Users should not install Ollama manually or use Terminal/PowerShell.

After rebuilding release artifacts, update download sizes and SHA256 values in the landing setup docs before publishing embeds.
