# Natas Level 3 → 4

**Goal:** Find the next level's password by following a clue in the page and checking the site's crawler instructions.

## Walkthrough

1. Sign in to [Natas Level 3](http://natas3.natas.labs.overthewire.org/) with the credentials from Level 2.
2. The page looks almost empty. Open Developer Tools with `F12` or `Ctrl + Shift + I`, then select **Elements**.
3. Expand the `body` element and inspect the main content area. You should find an HTML comment. It hints that search engines will not find the information this time.
4. Think about how search-engine crawlers receive instructions from a website. A common place to check is `robots.txt`.
5. Open the site's robots file:

   ```text
   http://natas3.natas.labs.overthewire.org/robots.txt
   ```

6. Read the directives. The file contains:

   ```text
   User-agent: *
   Disallow: /s3cr3t/
   ```

   `User-agent: *` applies the rule to all crawlers. `Disallow` asks them not to crawl the listed path.

7. Open the path revealed by the rule:

   ```text
   http://natas3.natas.labs.overthewire.org/s3cr3t/
   ```

8. Inspect the resources available there. The exposed user file contains entries in a `username:password` format. Find the entry for `natas4`.
9. Use that password to sign in to [Natas Level 4](http://natas4.natas.labs.overthewire.org/).

> **Keep credentials private.** Do not include the password in this write-up or upload an unredacted screenshot of the user file.

## Why it works

The HTML comment nudges us toward search engines. That leads to `robots.txt`, a public file that gives cooperative crawlers instructions about which paths they should avoid.

The `Disallow` entry reveals the `/s3cr3t/` path. It does not protect that path. Anyone can still request it directly unless the server applies real access controls.

## Key lesson

**robots.txt is not a security feature.** It manages crawler behavior; it does not make a directory private. Never rely on hidden paths or crawler instructions to protect credentials. Store sensitive files outside the public web root and enforce authentication and authorization on the server.

## Screenshots to add

Upload redacted screenshots into this folder:

- `screenshots/01-html-comment.png` — the hint in the Elements panel.
- `screenshots/02-robots-txt.png` — the `User-agent` and `Disallow` directives.
- `screenshots/03-secret-directory.png` — the directory contents, with any sensitive values hidden.
- `screenshots/04-user-file-redacted.png` — the relevant file with **all passwords masked**.

Add the images to this README after uploading. Do not publish the original credential screenshot.

## Learn more

- [Detailed learning notes on Notion](https://app.notion.com/p/440b89fa2de381fa8db3ee097a76ba8f)
- [My GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)
- [Google — robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)

*Write-up based on my own lab investigation. Credentials are intentionally excluded.*
