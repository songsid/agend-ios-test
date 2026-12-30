# agend-ios-test

Private static page for a macOS Cloud Agent trial. This repository has no application source, no real data, and no secrets.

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

Open this private repository in the Agents Window, choose **Cloud**, and choose **macOS**. Paste the prompt below. Nothing in this repository starts a run.

## Run prompt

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
