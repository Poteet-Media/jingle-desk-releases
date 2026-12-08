# Jingle Desk

Jingle Desk is a tool from PoteetMedia that helps write radio jingle scripts and commercial announcement scripts. It builds Suno-ready music prompts and draft voice-over scripts, and it has a five-step Sponsor Announcement path for writing a spec commercial. It checks each station's license type, so commercial stations get commercial announcement copy and noncommercial and LPFM stations get underwriting-safe acknowledgements.

It runs in your browser on your own computer. Nothing is sent anywhere, and your work is saved only in that browser.

**Version 0.2.0, early release.**

> **Heads up: Jingle Desk is not a signed application yet.** It isn't signed with a Windows code-signing certificate, so Windows and your browser may warn you before running it. That warning is expected for unsigned apps. The steps below show how to let it run. A signed version is planned for a later release.

## Letting the unsigned app run (Windows)

1. **When downloading:** if your browser says `JingleDesk.exe` "isn't commonly downloaded" or "could harm your device," choose **Keep** (in Edge, click the **...** menu next to the download, then **Keep**, then **Keep anyway**; in Chrome, choose **Keep**).
2. **When opening:** if a blue **"Windows protected your PC"** (SmartScreen) window appears, click **More info**, then **Run anyway**.
3. **If it still won't open:** right-click `JingleDesk.exe`, choose **Properties**, check **Unblock** at the bottom of the General tab, click **OK**, then double-click it again.

You only need to do this once per download. Only download Jingle Desk from this page.

## Downloads

Get both files from the [ver0.2.0 release](https://github.com/Poteet-Media/jingle-desk-releases/releases/tag/ver0.2.0):

| File | For |
|---|---|
| `JingleDesk.exe` | Windows. No install and no Python needed. |
| `JingleDesk-web-ver0.2.0.zip` | Windows, Mac, or Linux, using Python 3.9 or later. |

### Windows: JingleDesk.exe

1. Download `JingleDesk.exe`.
2. Double-click it. A small console window opens, and Jingle Desk opens in your browser on your own computer (a local address like `http://127.0.0.1:54321/`).
3. When you're done, close the console window (or press Ctrl+C in it) to stop the app.

Because the app isn't signed yet, Windows may warn you first. See [Letting the unsigned app run](#letting-the-unsigned-app-run-windows) above.

### Browser version: JingleDesk-web-ver0.2.0.zip

1. Download `JingleDesk-web-ver0.2.0.zip` and unzip it.
2. Start the included launcher:
   - **Windows:** double-click `start-server.bat`.
   - **Mac or Linux:** open a terminal in the unzipped folder and run `sh start-server.sh` (or `python3 jingle_desk.py`).
   - **Any system with Python 3.9 or later:** run `python3 jingle_desk.py` in the unzipped folder.
3. Your browser opens Jingle Desk on your own computer. Press Ctrl+C or close the launcher window to stop it.

You can also open `index.html` directly in a browser. Jingle Desk works more reliably when started with the launcher.

## Your work

Everything you type is saved only in your own browser on your own computer. Different browsers or computers don't share saved work.

---

© 2026 PoteetMedia. All rights reserved.
