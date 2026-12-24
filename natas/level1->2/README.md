# Natas Level 1 → 2

**Goal:** Find the next level's password in the page's HTML.

## Walkthrough

1. Open [Natas Level 1](http://natas1.natas.labs.overthewire.org/) and sign in with the credentials from the previous level.
2. Read the page message. It says that right-clicking is blocked. This is a browser-side restriction; it does not protect the HTML document.
3. Open Developer Tools with `F12` or `Ctrl + Shift + I`.
4. Select **Elements**. This panel shows the page's live DOM—the structure the browser has built from the HTML.
5. Expand the `body` element and find the main content container (in this page, a `div` with the id `content`).
6. Inspect the content inside that element. Look for an HTML comment, shown in the Elements tree even though it is not displayed on the page. You can also use `Ctrl + F` in the Elements panel and search for `natas2` or `password`.
7. The comment contains the next level's password. Use it to sign in to [Natas Level 2](http://natas2.natas.labs.overthewire.org/).

> Do not publish the password. Check screenshots carefully before uploading; redact credentials and other sensitive values.

## Why it works

The page uses an `oncontextmenu` JavaScript handler to block the normal right-click menu. That only prevents one browser interaction. It does not remove the HTML comment or stop someone from inspecting the document with Developer Tools.

## Key lesson

**Hidden from the page's design does not mean secret.** Never put passwords, API keys, tokens, or other secrets in client-side HTML or JavaScript. Enforce access control on the server.

## Screenshots

Embed screenshots directly in this README near the step they demonstrate. No separate screenshots folder is needed. Redact passwords before embedding.

## Learn more

- [Detailed learning notes on Notion](https://app.notion.com/p/440b89fa2de3812a8f82d8ad1c0976c4)
- [GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)

*This write-up records the investigation. Challenge credentials are intentionally omitted.*
