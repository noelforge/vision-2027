# Vision 2027 — Faith. Focus. Freedom.

A self-contained static vision board. This local copy contains the original published HTML, CSS, JavaScript, and artwork. No dependencies, database, account, or API keys are required.

## Run locally in VS Code

1. Extract the ZIP and open the **Vision-2027** folder in VS Code.
2. Open the integrated terminal (Terminal > New Terminal).
3. Start a local server using one of these commands:

Windows (Python installed):
```powershell
py -m http.server 8000
```

Linux / WSL / macOS:
```bash
python3 -m http.server 8000
```

Alternatively, if you have the Live Server VS Code extension, right-click index.html and choose Open with Live Server.

4. Open http://localhost:8000 in your browser. Press Ctrl+C in the terminal to stop the server.

Use an HTTP server rather than opening index.html directly so that local storage and canvas wallpaper downloads work reliably.

## Files

- index.html — page structure and dialogs
- style.css — responsive black-and-gold styles
- app.js — themes, goals, countdown, journaling, data backup/restore, and wallpaper export
- assets/ — locally stored cinematic artwork

## Your data

Personal milestones, reflections, and gratitude entries are saved in your current browser's localStorage. They are not sent to a server. Browser data is separate for different origins, including localhost and the private hosted site; changing the port can also change the storage origin. Use **Export my data** and **Restore data** in the footer to move or back up progress.

The ZIP includes no personal entries, hosted deployment metadata, or credentials. Nothing is published by running locally.
