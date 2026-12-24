# Natas Level 1 → 2

**Goal:** Find the next level's password in the page's HTML.

## My walkthrough

1. I opened [Natas Level 1](http://natas1.natas.labs.overthewire.org/) and signed in with the credentials from the previous level.
2. The page told me that right-clicking was blocked. My first thought was that this restriction might be the main obstacle. But it only affects one browser action; it does not prove that the HTML is protected.
3. I opened Developer Tools with `F12` (or `Ctrl + Shift + I`) and selected **Elements**.
4. I expanded the `body` element and looked inside the main content container, the `div` with id `content`.
5. While inspecting the markup, I noticed an HTML comment. It was not visible on the page, but it was still present in the DOM. I could also search the Elements panel with `Ctrl + F` for `natas2` or `password`.
6. The comment contained the next-level password. I used it to sign in to [Natas Level 2](http://natas2.natas.labs.overthewire.org/).

> I have left the password out of this write-up. Never publish challenge credentials or screenshots that expose them.

## What clicked for me

The page used an `oncontextmenu` JavaScript handler to show an alert and stop the normal right-click menu. That made the page harder to interact with in one particular way, but it did not remove the HTML comment.

I realised that **hiding something from the rendered page is not the same as protecting it**. The browser had already received the document, so I could inspect it with Developer Tools.

## Security takeaway

Secrets do not belong in HTML comments, JavaScript, or other client-side resources. Keep them server-side and enforce authorization on the server.

## Screenshots

I place screenshots directly beside the step they support. Before embedding one, I redact the password and any other sensitive values.

## Learn more

- [Detailed learning notes on Notion](https://app.notion.com/p/440b89fa2de3812a8f82d8ad1c0976c4)
- [My GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)
