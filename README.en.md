# secretary.ai

English | [한국어](README.md)

An AI assistant that runs on your desktop. Chat with it, manage your schedule together, and keep several assistants, each with its own personality.

This repository is **where the installer and update files are published**. It does not contain source code.

## Download

- [Download the latest version](https://github.com/Sonofe-labs/secretary.ai-releases/releases/latest)
- [Product page](https://sonofe.com/secretary)

You only need `secretary.ai-Setup-x.y.z.exe`. The other files are used by the app when it updates.

## Features

### Chat with your assistants
- Keep up to 5 assistants, each with its own name, speaking style (persona), and profile picture.
- Each assistant has its own ongoing conversation. Pick who to talk to from the tabs at the top of the chat screen.
- Past conversations are summarized into memories, so the assistant picks up where you left off.

### Schedule
- View, add, and edit events in the calendar, including weekly and monthly repeating events.
- Ask your assistant to add, change, or delete events in plain words. Nothing changes until you approve it on a confirmation card.
- Keep a calendar widget on your desktop.

### Convenience
- Stays in the notification area (tray) when you close the window, and can start with Windows.
- When a new version is out, just restart to update.
- Korean and English interface.

## Getting started

1. Download and run the installer.
2. In **AI & assistant**, add the AI you want to use under **Model connections** (Claude, OpenAI, or a local model).
3. To use Claude or OpenAI, enter your own API key. Usage is billed by that service.
4. Under **Assistant**, set your assistant's name, persona, and picture, then save.
5. Start chatting.

## If Windows shows a warning during installation

The installer is not signed with a code signing certificate, so you may see a "Windows protected your PC" screen.
Click **More info → Run anyway** to install.

To check that the file is the original, compare it with the SHA-256 value in the release notes.

```powershell
Get-FileHash .\secretary.ai-Setup-x.y.z.exe -Algorithm SHA256
```

## Your data

- Chat history, memories, events, and settings are stored on your PC.
- API keys are encrypted with Windows' built-in encryption before they are stored.
- When you use Claude or OpenAI, your messages are sent to that service to generate replies. Local models keep everything on your PC.
- Chat history, memories, AI connections and assistant settings, and personas you added can be deleted by category in **Settings → Delete data**.
