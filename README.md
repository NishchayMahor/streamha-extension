<p align="center"><img src="assets/readme-banner.png" alt="Streamha: same frame, same second" width="100%"></p>

# <img src="assets/icon-128.png" alt="" width="32" height="32"> Streamha browser extension

Version 1.0.0 · [streamha.fly.dev](https://streamha.fly.dev) · [Releases](https://github.com/NishchayMahor/streamha-extension/releases/latest)

[Streamha](https://streamha.fly.dev) is a free way to watch things together. Make a room, share the link, and everyone's
video stays in sync, with chat on the side. It plays YouTube, Twitch, Vimeo, direct video and HLS links,
and local files. There is no account to make and there are no ads.

This extension adds one more thing: synced playback on streaming sites like Netflix, Prime Video and
Disney+, for groups where everyone has their own account. Each person watches on their own login in
their own tab; the extension keeps play, pause and seeking in step with the room.

The source code is private; this repository distributes the built extension.

## Look

<p align="center">
  <img src="assets/room.png" width="64%" alt="A Streamha room playing a video, with chat on the side">
  <img src="assets/popup.png" width="32%" alt="The extension popup syncing a tab to a room">
</p>

## Install

The easiest way is the guided page: **[https://streamha.fly.dev/install](https://streamha.fly.dev/install)**.

You can also download the zips from [GitHub Releases](https://github.com/NishchayMahor/streamha-extension/releases/latest) or straight from the
site ([Chrome](https://streamha.fly.dev/download/streamha-chrome.zip), [Firefox](https://streamha.fly.dev/download/streamha-firefox.zip)).

Store listings for Chrome Web Store, Firefox Add-ons and Edge Add-ons are on the way. Until then, load
the extension yourself with one of the options below. It takes about a minute.

### Chrome, Edge or Brave

1. Download [streamha-chrome.zip](https://streamha.fly.dev/download/streamha-chrome.zip) and unzip it, or clone this
   repository and use its `chrome/` folder.
2. Open `chrome://extensions` (in Edge, `edge://extensions`; in Brave, `brave://extensions`).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the unzipped folder (the one that contains `manifest.json`).
5. Pin the Streamha icon so it is easy to reach.

Keep the folder where it is: the browser loads the extension from it.

### Firefox

1. Download [streamha-firefox.zip](https://streamha.fly.dev/download/streamha-firefox.zip) and unzip it, or clone this
   repository and use its `firefox/` folder.
2. Open `about:debugging` and click **This Firefox**.
3. Click **Load Temporary Add-on...** and choose `manifest.json` inside the folder.

Firefox removes temporary add-ons when it restarts, so you will need to load it again after a restart
until the Firefox Add-ons listing is live. Firefox 128 or newer is required.

## Snippets

### Install with your AI agent

If you use an AI agent that can run commands on your computer (Claude Code, Codex, Cursor and so on),
copy this prompt and paste it in:

```text
Install the Streamha browser extension for me.
1. Download https://streamha.fly.dev/download/streamha-chrome.zip
   (for Firefox, use https://streamha.fly.dev/download/streamha-firefox.zip instead).
2. Unzip it into a folder I will keep, for example ~/streamha-extension. Do not delete that folder later.
3. Then walk me through loading it, one step at a time:
   - Chrome, Edge or Brave: open chrome://extensions (edge://extensions in Edge), turn on
     Developer mode, click "Load unpacked" and pick the unzipped folder.
   - Firefox: open about:debugging, click "This Firefox", click "Load Temporary Add-on..." and pick
     manifest.json inside the unzipped folder.
4. Tell me to pin the Streamha icon to the toolbar, and remind me that in Firefox a temporary
   add-on is removed when Firefox restarts.
```

### Quick install from the latest release

Chrome, Edge or Brave:

```bash
curl -LO https://github.com/NishchayMahor/streamha-extension/releases/latest/download/streamha-chrome.zip && unzip streamha-chrome.zip -d ~/streamha-extension
```

Firefox:

```bash
curl -LO https://github.com/NishchayMahor/streamha-extension/releases/latest/download/streamha-firefox.zip && unzip streamha-firefox.zip -d ~/streamha-extension
```

### Clone

Or clone this repository and load its `chrome/` or `firefox/` folder:

```bash
git clone https://github.com/NishchayMahor/streamha-extension
```

Then load the folder as described under Chrome or Firefox above.

## How to use it

1. Open or join a room on [streamha.fly.dev](https://streamha.fly.dev).
2. Open the show or video in another tab, on your own account.
3. Click the Streamha icon in that tab, paste the room link, and press **Join room in this tab**. That tab now follows the room.

## Permissions

The extension only touches the tab you click it on. Here is what each permission is for:

- **activeTab**: lets the extension reach the current tab, and only after you click its icon there.
- **scripting**: adds the small sync script to that tab so it can find the video and play, pause and seek it.
- **storage**: remembers your room, server and display name on your device, so you do not retype them.
- **contextMenus**: adds "Add to Streamha room" to the right-click menu for pages, links and videos.
- **Optional access to sites** (`<all_urls>`, off by default): some sites put the player inside a frame
  from another site. Only then does the extension ask, for that one site, and only when you press Allow.
  The "Allow on all sites" switch in the popup grants it everywhere; you can turn it off at any time.

## Privacy

Chat is never stored on disk, there are no accounts, and there are no tracking cookies. The extension
talks only to the Streamha server for the room you join. Full details are in the
[privacy policy](https://streamha.fly.dev/privacy).

## Links

- App: [https://streamha.fly.dev](https://streamha.fly.dev)
- Install guide: [https://streamha.fly.dev/install](https://streamha.fly.dev/install)
- Downloads: [GitHub Releases](https://github.com/NishchayMahor/streamha-extension/releases/latest)
- Privacy policy: [https://streamha.fly.dev/privacy](https://streamha.fly.dev/privacy)
- Terms: [https://streamha.fly.dev/terms](https://streamha.fly.dev/terms)
- Support: [https://streamha.fly.dev/support](https://streamha.fly.dev/support)

## License

The extension is proprietary; see [LICENSE](LICENSE). Third-party licences are in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
