# agend-ios-test

Public page for a macOS Cloud Agent trial. This repository has no application source, no real data, and no secrets.

## macOS selection

`.cursor/environment.json` uses the field that selects the machine:

```json
{
  "platform": "macos"
}
```

`platform` is that field. `"macos"` selects macOS. The other values are `"ubuntu"` and `"windows"`. With no `platform`, the environment runs Ubuntu. On macOS, do not set `build`, `image`, `snapshot`, or `shell`.

Source: [macOS Cloud Agents](https://docs.grok.com/build/agents-window/cloud-agent/macos).

## Start the run yourself

Open this repository in the Agents Window, choose **Cloud**, and choose **macOS**. Paste one prompt below. Nothing in this repository starts a run.

## Run 1

```
You are on a macOS Cloud Agent. This repository is only a static test page. Do not add dependencies, do not print tokens, and do not change files unless a step cannot be done otherwise.

1. Confirm the OS is macOS. List simulators with `xcrun simctl list devices available`. Boot one iPhone simulator.
2. From the repository root, serve the page: `python3 -m http.server 8000`.
3. Open Safari in that simulator to the Mac host's localhost: http://127.0.0.1:8000/
4. Hide the hardware keyboard so the iOS software keyboard is visible. Tap the textarea. Type a short made-up English sentence with the software keyboard. If a Zhuyin keyboard is available, switch to it and type a few Zhuyin syllables as well.
5. Rotate the simulator to landscape, then back to portrait.
6. Take a screenshot after the page loads, after English typing, after Zhuyin if you tried it, and after each rotation.
7. Report what worked and what failed: simulator boot, Safari opening the host localhost, software keyboard, Zhuyin, rotation, and whether the status line kept changing every second. Include the screenshots.
```

## Page

`index.html` shows three made-up rows, a status line that rewrites itself every second, a textarea, and a last-input readout. Serve it from this directory with `python3 -m http.server`.

## Run 2

One run, at most 45 minutes. The before build is the published package `@songsid/agend@2.5.1-beta.12`. The after build is branch `fix/m5923-kb-glitches` on https://github.com/songsid/AgEnD. Paste this prompt. Do not commit a fleet config or a sign-in code. Recordings go on branch `results-run2` only.

```
You are on a macOS Cloud Agent in this repository. Stop at 45 minutes from the start and report whatever state you reached, even mid-step. Use made-up names only. Do not sign in to an AI vendor, do not enter a bot token, an API key, or a registry password, and do not print a sign-in code. A sign-in code must not be visible in a recording.

1. Confirm the OS is macOS. Note the clock. You must stop at 45 minutes. If that time arrives, interrupt the current recording, push the videos you already have, and report.
2. Before build. Install the published package, with no registry login:
   npm install -g @songsid/agend@2.5.1-beta.12
   If that version is missing, or npm asks you to log in, do not log in. Stop and report that. Do not copy files from any other machine.
3. On this Mac only, make a new empty folder ~/desk-note and a throwaway web-only fleet config. No chat channel, no token, no .env secrets. One instance named desk, working directory ~/desk-note. Leave the config and that folder uncommitted. Do not install a coding CLI to satisfy setup.
4. Start the fleet with that published package. The dashboard listens on http://127.0.0.1:19280/. If it does not listen, report the error and stop.
5. Print a one-time web sign-in code with agend web --code. Boot one iPhone simulator (xcrun simctl list devices available, then xcrun simctl boot). Hide the hardware keyboard. Open Simulator Safari to http://127.0.0.1:19280/ and sign in with that code. Open the desk chat. Send one short made-up sentence so a plain message is on screen. After the chat is open, the code must be off the screen. Do not put the code in the report or in any file you commit.
6. Open Settings, then Look, then Phone keyboard. Choose "The chat moves with the keyboard".
7. Make a videos directory. For each cycle 1, 2, and 3, with the keyboard down, start:
   xcrun simctl io booted recordVideo --codec h264 videos/before-chat-1.mp4
   Use before-chat-2.mp4 and before-chat-3.mp4 for the later cycles. Then tap the text line, tap the box's outer padding (the empty padding around the one-line box, not a button), type a few made-up characters, and tap the plain message so the keyboard closes. When the keyboard is down, interrupt the recorder and wait until it exits. Keep the command's own output, including any frame-rate line.
8. Set Phone keyboard to "Only the input box moves". Record three cycles the same way, to videos/before-box-1.mp4, videos/before-box-2.mp4, and videos/before-box-3.mp4.
9. After build. Stop the fleet. In a new folder outside this repository:
   git clone --branch fix/m5923-kb-glitches --depth 1 https://github.com/songsid/AgEnD.git
   Then npm ci and npm run build there. Start the fleet with node dist/cli.js from that folder and the same throwaway config. If the dashboard does not listen on http://127.0.0.1:19280/, report the error and still push the before videos. If the page asks you to sign in again, get a new code and keep it off the recording and out of the report. Open the desk chat.
10. Set Phone keyboard to "The chat moves with the keyboard". Record three cycles to videos/after-chat-1.mp4, videos/after-chat-2.mp4, and videos/after-chat-3.mp4.
11. Set Phone keyboard to "Only the input box moves". Record three cycles to videos/after-box-1.mp4, videos/after-box-2.mp4, and videos/after-box-3.mp4.
12. From this repository, create branch results-run2. Commit only the mp4 files. Do not commit a fleet config, a sign-in code, or any other file. Push origin results-run2.
13. Report each video path and the frame-rate line that recording printed for it. If a recording printed no frame rate, say that. Do not include the sign-in code.
```
