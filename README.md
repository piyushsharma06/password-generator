# 🔐 Vault — Password Generator

A cryptographically secure, random password generator built with vanilla HTML, CSS & JavaScript. Runs entirely client-side — no data ever leaves your browser.

## Features

- **Adjustable length** — 6 to 48 characters via slider
- **Character set toggles** — uppercase, lowercase, numbers, symbols
- **Exclude ambiguous characters** — optionally skip `l 1 I O 0` for easier reading
- **Guaranteed coverage** — at least one character from every selected set
- **Cryptographically secure randomness** — uses `crypto.getRandomValues()`, not `Math.random()`
- **Entropy & strength display** — see exactly how strong your generated password is
- **One-click copy**
- **100% client-side** — no backend, no network calls, no data storage

## Demo

Open `index.html` in any modern browser — no installation or server required.

## Tech Stack

- HTML5
- CSS3 (custom properties, responsive layout)
- Vanilla JavaScript — Web Crypto API for secure random generation

## How It Works

1. Selected character sets (uppercase, lowercase, numbers, symbols) are combined into a pool.
2. `crypto.getRandomValues()` generates cryptographically secure random indices — far less predictable than `Math.random()`.
3. One character from each selected set is guaranteed, then the rest of the length is filled randomly and shuffled (Fisher-Yates).
4. Entropy is calculated as `length × log2(pool size)` and mapped to a strength label.

## Project Structure

```
password-generator/
├── index.html      # Complete app (HTML + CSS + JS)
└── README.md
```

## Run Locally

```bash
git clone https://github.com/piyushsharma06/password-generator.git
cd password-generator
```

Then just open `index.html` in your browser.

## Related Project

Check out the companion tool: [Password Strength Checker](https://github.com/piyushsharma06/password-strength-checker)

## License

This project is open source and available under the [MIT License](LICENSE).
