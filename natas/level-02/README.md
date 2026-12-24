# Natas Level 2 → 3

**Goal:** Find the next level's credential by inspecting resources exposed by the page.

## Walkthrough

1. Sign in to [Natas Level 2](http://natas2.natas.labs.overthewire.org/) with the credentials from the previous level.
2. The page looks almost empty. Don't stop there—check what the browser loads.
3. Open Developer Tools with `F12` (or `Ctrl + Shift + I`) and select **Network**.
4. Reload the page while Network is open. Look through the requests for an image named `pixel.png`.
5. Select that request and inspect its URL. The resource is under `/files/`, which gives you a useful directory path to investigate.
6. Open the directory in the browser:

   ```text
   http://natas2.natas.labs.overthewire.org/files/
   ```

7. The server displays an **Index of /files** listing. It includes `pixel.png` and `users.txt`.
8. Open `users.txt`:

   ```text
   http://natas2.natas.labs.overthewire.org/files/users.txt
   ```

9. The file uses a `username:password` format. Find the line for `natas3` and use its password to sign in to [Natas Level 3](http://natas3.natas.labs.overthewire.org/).

> **Credential safety:** The file contains credentials. Do not copy passwords into this repository or publish screenshots showing them. Redact every credential before sharing evidence.

## What happened?

The page loaded an image from the `/files/` directory. Visiting that directory showed a server-generated file listing, which revealed `users.txt`. The file was publicly readable and contained the next account's credential.

## Directory listing is not directory traversal

- **Directory listing:** The server displays the files in a directory.
- **Directory traversal:** A path manipulation flaw (often involving `../`) may let someone access files outside the intended directory.

This challenge demonstrates directory listing and information disclosure—not directory traversal.

## Security lesson

Disable directory indexing when it is not needed, keep credentials outside the public web root, and enforce access controls on sensitive files. If credentials are exposed, remove the exposure and rotate them.

## Learn more

- [Detailed explanation and learning notes on Notion](https://app.notion.com/p/440b89fa2de381e98883ee2893835ac8)
- [My GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)
- [Apache — mod_autoindex](https://httpd.apache.org/docs/2.4/mod/mod_autoindex.html)

*Lab write-up based on my own investigation. Passwords and unredacted credential screenshots are intentionally excluded.*
