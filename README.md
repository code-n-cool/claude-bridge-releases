# Claude Bridge releases

Downloads for **Claude Bridge**: a desktop app for Windows and Linux that uses the Claude API to work in your Chrome and other apps, plus the **Command Center** that runs on your own server to manage several computers.

This repository holds only the release files. **[Get the latest release →](../../releases/latest)**

## Which file do I need?

| File | For |
|---|---|
| `Claude-Bridge-<version>-windows-setup.exe` | Windows. It isn't code-signed yet, so SmartScreen warns: click **More info → Run anyway**. |
| `Claude-Bridge-<version>-linux-x86_64.AppImage` | Any Linux: `chmod +x` it, then run it. |
| `Claude-Bridge-<version>-linux-amd64.deb` | Ubuntu or Debian: `sudo apt install ./Claude-Bridge-<version>-linux-amd64.deb` |
| `Claude-Bridge-extension-<version>.zip` | The Chrome extension, for both systems. |
| `Claude-Bridge-command-center-<version>.tar.gz` | The Command Center server, for a VPS with Docker. |

## Set up a computer

1. Install the app and start it once. It registers itself with Chrome, Chromium, Edge and Brave.
2. Unzip the extension. In Chrome, open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose the unzipped folder.
3. In the app's **Settings**, paste your Claude API key (console.anthropic.com → API Keys) and click **Save**.

## Set up the Command Center (optional)

1. On your VPS, unpack the `command-center` archive, copy `.env.example` to `.env` and fill it in. Each line is explained there.
2. Run `docker compose up -d` and open the dashboard.
3. Pair each computer from its **Settings → Command Center** with a code from the dashboard's **Add a device**.

Computers paired with a Command Center update themselves to new releases when they're idle. The Chrome extension is updated by hand: unzip the new one over the old folder and click reload in `chrome://extensions`.
