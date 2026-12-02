<h1 align="center">eeny.</h1>

<p align="center">
  A shake-to-decide web app for iPhone.<br>
  Spin a wheel, roll dice, flip a coin, draw a card or ask the ball, and let chance make the call.
</p>

<p align="center">
  <a href="https://Ar1zX.github.io/eeny/"><b>Open the app</b></a> ·
  <a href="#install-on-iphone">Install on iPhone</a> ·
  <a href="#how-it-works">How it works</a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-151412?style=flat-square">
  <img alt="Installable web app" src="https://img.shields.io/badge/PWA-installable-B93B14?style=flat-square">
  <img alt="No build step" src="https://img.shields.io/badge/build-none-6B685F?style=flat-square">
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-0-6B685F?style=flat-square">
</p>

<p align="center">
  <img src="assets/overview.png" alt="Eeny screens: options wheel, numbers, yes or no, surprise cards and the fortune ball" width="100%">
</p>

## What it is

Eeny is a small personal tool for the moments when a decision is harder than it should be. It works in two ways: pick from a range you set yourself (your own lists, a number range, a chance of yes), or let it be fully random. Shake the phone and it answers.

The name comes from the counting-out rhyme "eeny, meeny, miny, moe", which kids use to pick one from a group.

It is a single HTML file with no framework, no build step and no account. Everything runs on the device.

## Features

| Page | What it does |
| --- | --- |
| **Options** | A wheel built from your own lists (for example "Dinner" or "Weekend"), or a random mix. Optional "don't repeat picks" so items already picked are skipped. |
| **Numbers** | Dice, d20, 1 to 100 or any custom range up to 999. |
| **Yes / No** | A coin flip with an adjustable chance of yes, from always no to always yes. |
| **Surprise** | Draw a card from the Eat, Do and Go pools, or add your own pool. |
| **Ask** | Type a question and shake for one of 20 answers (10 yes, 5 maybe, 5 no). |

Also:

- **Shake to trigger** on every page. On a computer, press `S`.
- **Works offline** after the first visit.
- **No sound.** Feedback is visual only.
- **Local flavour.** Answers and captions are written in New Zealand English ("Sweet as", "Yeah, nah"), and the built-in lists include Auckland places and food.

## Install on iPhone

1. Open the app in **Safari**: `https://Ar1zX.github.io/eeny/`
2. Tap **Share**, then **Add to Home Screen**.
3. Open Eeny from the home screen icon.
4. Tap **Enable shake** once and allow motion access. iOS only allows this after a tap.

Opening it from the home screen gives the full screen. In a normal Safari tab the toolbars take some of the height, so the options page may need a small scroll.

## How it works

- **Fair randomness.** Picks use `crypto.getRandomValues` with rejection sampling, so every item has exactly the same chance. Shuffling uses Fisher–Yates.
- **Shake detection.** It listens to `devicemotion`, triggers when acceleration passes a threshold, then waits 1.2 seconds before it can trigger again.
- **Offline and install.** A web app manifest and a service worker (cache first) make it installable and let it open without a connection.
- **Storage.** Your lists are saved in the browser's `localStorage` on your device. Nothing is sent anywhere.
- **Design.** One set of CSS variables drives the colours (warm beige, black pill buttons, one orange-red accent), with Hanken Grotesk and DM Mono as the typefaces.

## Project structure

```
.
├── index.html             The whole app: markup, styles and scripts
├── manifest.webmanifest   Name, colours and icons for installation
├── sw.js                  Service worker (offline cache)
├── icon-180.png           Home screen icon (iOS)
├── icon-192.png           App icon
├── icon-512.png           App icon (large)
└── assets/                Images used by this README
```

## Run it locally

There is no build step. Open `index.html` in a browser, or serve the folder with any static server. Shaking needs HTTPS on iPhone, so test it on the deployed site and use the `S` key on a computer.

## Hosting

The app is hosted on GitHub Pages. After changing it, increase the `VERSION` string in `sw.js` so installed copies refresh.

## Privacy

Eeny has no accounts, no analytics and no server. The one network request it makes is for the two typefaces from Google Fonts, and they are cached for offline use afterwards.

## Credits

- Typefaces: [Hanken Grotesk](https://fonts.google.com/specimen/Hanken+Grotesk) and [DM Mono](https://fonts.google.com/specimen/DM+Mono), both under the SIL Open Font License.

## License

[MIT](LICENSE)
