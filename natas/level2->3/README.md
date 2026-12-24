# Natas Level 2 → 3

**Goal:** Find the next level's password by investigating resources exposed by the page.

## Walkthrough

1. Open [Natas Level 2](http://natas2.natas.labs.overthewire.org/) and sign in with the credentials from Level 1.
2. The page looks almost empty. Instead of relying only on what is visible, inspect the resources the browser loads.
3. Open Developer Tools with `F12` or `Ctrl + Shift + I`, then select **Network**.
4. Reload the page while the Network panel is open. Find the request for `pixel.png`. <img width="1600" height="825" alt="image" src="https://github.com/user-attachments/assets/21c74b1c-3e6a-4a4b-aeec-d9187e48c22e" />

5. Select the image request and inspect its URL. It is served from the `/files/` path. That path is a useful lead.
6. Open the directory URL in the browser:

   ```text
   http://natas2.natas.labs.overthewire.org/files/
<img width="1600" height="326" alt="image" src="https://github.com/user-attachments/assets/450a99a5-eee1-4f8f-8ff6-2a1ba6264478" />
   ```

7. The server returns an **Index of /files** page. It lists `pixel.png` and `users.txt`.
8. Open the text file:

   ```text
   http://natas2.natas.labs.overthewire.org/files/users.txt
   ```
![Uploading image.png…]()

9. The file uses a `username:password` format. Find the entry for `natas3` and use its password to sign in to [Natas Level 3](http://natas3.natas.labs.overthewire.org/).

> **Do not publish credentials.** The file contains multiple account entries. Redact every password in screenshots before adding them to this repository.

## What happened?

The page loaded a small image from `/files/`. Visiting that directory showed a server-generated file listing, which revealed `users.txt`. The file was publicly readable and contained the next account's credential.

## Directory listing vs. directory traversal

- **Directory listing:** The server displays the files inside a directory.
- **Directory traversal:** A path-manipulation flaw (often involving `../`) may allow access to files outside the intended directory.

This level demonstrates **directory listing and information disclosure**, not directory traversal.

## Security lesson

Disable directory indexing when it is not needed. Keep credentials outside the public web root and restrict access to sensitive files. If credentials are exposed, remove the exposure and rotate them.

## Evidence to add

Upload redacted screenshots into this level's `screenshots/` folder using these names:

- `01-page.png` — the initially minimal page.
- `02-network-pixel.png` — the Network panel showing the `pixel.png` request.
- `03-files-directory.png` — the directory listing showing filenames only.
- `04-users-txt-redacted.png` — the `users.txt` format with **all password values fully hidden**.

After uploading, add the matching image links here. Do not upload the unredacted `users.txt` screenshot.

## Learn more

- [Detailed learning notes on Notion](https://app.notion.com/p/440b89fa2de381e98883ee2893835ac8)
- [GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)
- [Apache documentation — mod_autoindex](https://httpd.apache.org/docs/2.4/mod/mod_autoindex.html)

*Write-up based on my own lab investigation. Passwords and unredacted credential screenshots are intentionally excluded.*
