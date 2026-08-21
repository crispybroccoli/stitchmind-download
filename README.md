# StitchMind Downloads

Public release downloads for StitchMind.

Release `v1.0.0` should include platform installers for:

- Windows: `StitchMindSetup-1.0.0.exe`
- macOS Apple Silicon: `StitchMind-1.0.0-mac-arm64.dmg`
- macOS Intel: `StitchMind-1.0.0-mac-x64.dmg`

Installer behavior:

- StitchMind includes/provisions the Ollama local model runtime.
- Users should not install Ollama manually or use Terminal/PowerShell.
- The app keeps using the Ollama API at `127.0.0.1:11434` and model `llama3.2`.
- If the model is not already bundled, first launch/setup downloads it into the user's StitchMind app data folder.

After rebuilding release artifacts, update download sizes and SHA256 values in the landing setup docs before publishing embeds.
