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

Start this only after `@songsid/agend@2.5.1-beta.12` is on npm. One run, at most 45 minutes. Paste this prompt. Do not commit a fleet config or a sign-in code to this repository.

```
You are on a macOS Cloud Agent. Stop at 45 minutes from the start and report whatever state you reached, even mid-step. Use made-up names only. Do not sign in to an AI vendor, do not enter a bot token, an API key, or a registry password, and do not print a sign-in code. Do not commit, and do not push.

1. Confirm the OS is macOS. Note the clock. You must stop at 45 minutes.
2. Install the published package, with no registry login:
   npm install -g @songsid/agend@2.5.1-beta.12
   If that version is missing, or npm asks you to log in, do not log in. Fall back once: git clone --branch v2.5.1-beta.12 --depth 1 https://github.com/songsid/AgEnD.git into a new folder, then npm ci and npm run build there, and use node dist/cli.js as agend. If the tag is missing too, stop and report that. Do not copy files from any other machine.
3. On this Mac only, make a new empty folder ~/desk-note and a throwaway web-only fleet config. No chat channel, no token, no .env secrets. One instance named desk, working directory ~/desk-note. Leave the config and that folder uncommitted. Do not install a coding CLI to satisfy setup.
4. Start the fleet. The dashboard listens on http://127.0.0.1:19280/. If it does not listen, report the error and stop.
5. On this same Mac, print a one-time web sign-in code with agend web --code. Boot one iPhone simulator (xcrun simctl list devices available, then xcrun simctl boot). Hide the hardware keyboard. Open Simulator Safari to http://127.0.0.1:19280/ and sign in with that code. Do not put the code in the report or in a file you commit. Screenshot only after the chat is open.
6. Open the desk chat. Focus the composer. If a Zhuyin keyboard is available, switch to it, type a few syllables, and stop while the composition is still uncommitted. Screenshot that.
7. Type a short made-up sentence. If a working or status line is updating, type while it updates. If no agent is actually running, say so.
8. Use Reply on a message you sent so the reply bar is visible, focus the composer, and with the software keyboard up check that the reply bar sits above the keyboard. Screenshot.
9. Rotate to landscape, then back to portrait. Screenshot both. Say whether the draft and the reply bar stayed visible.
10. Report what worked and what failed: package or clone, dashboard, simulator Safari, sign-in, Zhuyin mid-composition, typing, reply bar above the keyboard, and rotation. Do not include the sign-in code.
```
