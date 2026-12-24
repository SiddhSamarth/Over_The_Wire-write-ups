# Natas Level 1 → 2

**Goal:** Find the next level's password in the page's HTML.

## Walkthrough

1. Open [Natas Level 1](http://natas1.natas.labs.overthewire.org/) and sign in with the credentials provided by the previous level.
2. Read the page message. It says that right-clicking has been blocked. This is a browser-side restriction, so it does not necessarily protect the page's HTML. <img width="1918" height="398" alt="image" src="https://github.com/user-attachments/assets/221a8217-bf80-4515-87ea-d530f579b578" />

3. Open Developer Tools:
   - Press `F12`, or
   - Press `Ctrl + Shift + I` on Linux/Windows.
4. Select the **Elements** tab. This panel shows the page's live DOM (the structure the browser is currently displaying).
5. In the Elements tree, find the main content area. Use the small disclosure arrows beside elements such as `body` and the content `div` to expand their child elements.
6. Look for an HTML comment. Comments are shown in the DOM but are not rendered as normal page text. You can also press `Ctrl + F` while the Elements panel is focused and search for a distinctive word such as `natas2` or `password`. <img width="1600" height="710" alt="image" src="https://github.com/user-attachments/assets/4eb24834-9df3-43bb-8a62-ca98f67202ed" />

7. Read the comment. It contains the password for `natas2`. Copy it for the next login, but do not paste the credential into this public write-up, a screenshot, or a commit.
8. Open [Natas Level 2](http://natas2.natas.labs.overthewire.org/) and sign in with username `natas2` and the password you found.

## What is happening?

The page uses an `oncontextmenu` JavaScript handler to show an alert and block the normal right-click menu. That only changes one browser interaction. It does not remove the HTML comment or prevent Developer Tools from inspecting the document.

The **Elements** panel shows the live DOM. It may differ from the original response if JavaScript has modified the page, but in this challenge the clue is present in the inspected document.

## Key lesson

**Hidden in the interface does not mean protected.** Never put passwords, API keys, tokens, or other secrets in client-side HTML or JavaScript. Enforce access control on the server.

## Learn more

- [Notion — detailed explanation and learning notes](https://app.notion.com/p/440b89fa2de3812a8f82d8ad1c0976c4)
- [GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)

*Lab note: This write-up documents the learning process. Challenge credentials are intentionally omitted.*
