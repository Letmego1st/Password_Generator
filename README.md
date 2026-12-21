# Password_Generator

A sleek, mobile-first password generator that runs entirely in your browser.
Nothing you generate is sent anywhere or saved — passwords exist only on
your device, and the recent-history list lives in memory for the current
session only.

## Features

- **Cryptographically secure randomness** via `crypto.getRandomValues`, with
  rejection sampling so every character is chosen without modulo bias
  (no `Math.random` anywhere).
- **Guaranteed coverage** — every password contains at least one character
  from each character type you select, shuffled into unpredictable positions.
- **Length slider + number input** (8–64 characters, default 16).
- **Toggles** for lowercase, uppercase, numbers, and symbols (at least one
  type always stays on), plus an **exclude look-alikes** option that removes
  ambiguous characters like `0 O 1 l I`.
- **Strength meter** with an entropy estimate in bits.
- **One-tap copy** to the clipboard with confirmation feedback, and a
  regenerate button.
- **Session-only recent history** with per-item copy and a clear button.
- **Accessible**: labeled controls, visible focus states, high contrast in
  light and dark mode, and `prefers-reduced-motion` support.
- **Add to Home Screen** ready, with theme color and an inline SVG icon.
- **Self-contained**: all CSS and JavaScript are inline in `index.html` —
  no CDNs, no external assets, works offline once loaded.

## Usage

Open `index.html` in any modern browser (or visit the deployed page below),
adjust the length and character types, then copy your password. Changing any
option instantly generates a fresh password.

## Technologies Used

HTML, CSS, JavaScript (Web Crypto API)

## Deploy

https://letmego1st.github.io/Password_Generator/
