# 🦝 Inspect-Element Heist

A cartoon vault-cracking puzzle game where your browser's **DevTools is the game controller**. The clues, keys and disabled buttons are hiding in the page's HTML attributes, CSS, local storage and console logs.

**Play:**  https://nbdy148-sys.github.io/Inspect-Elements-Heist

## How to play

1. Open DevTools: `F12` or `Ctrl+Shift+I` (Mac: `⌘+Option+I`), or right-click and choose **Inspect**.
2. Pick **Rookie** or **Pro** and start the heist.
3. Crack all **6 locks** before the clock runs out. Wrong guesses cost 10 seconds.

## The locks

| # | Lock | DevTools skill |
| - | ---- | -------------- |
| 1 | The Sloppy Guard | Reading HTML attributes in **Elements** |
| 2 | The Stubborn Wire | Editing a `disabled` button in **Elements** |
| 3 | The Invisible Memo | Toggling CSS in the **Styles** pane |
| 4 | The Badge Scanner | Reading **Local Storage** in the **Application** tab |
| 5 | The Chatty Guards | Reading logs in the **Console** |
| 6 | The Vault Door | Editing a **Local Storage** value |

## Difficulty

|        | Rookie | Pro |
| ------ | ------ | --- |
| Time   | 20 minutes | 12 minutes |
| Tips   | A detective tip on every lock | None |
| Clues  | Plain | Encoded (base64), hidden in CSS, or behind a console command |

## Features

- Every code is random each run and created only when its stage starts, so reading the page source won't give the answers away
- Countdown timer and best time per difficulty, saved in your browser
- Copy-to-clipboard result summary
- One file, no libraries, no backend, no tracking

## Run it yourself

Open `index.html` in a normal desktop browser tab, or host it on any static host (GitHub Pages, Netlify, Cloudflare Pages, itch.io). If your browser blocks local storage, the game falls back to cookies.

## Good to know

A player who reads the game's JavaScript can still work out the codes. That's fine: reading the code is part of the DevTools spirit.
