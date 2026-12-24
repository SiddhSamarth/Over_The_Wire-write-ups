# Natas Level 2 → 3

**Goal:** Find the next level's password by following a resource the page loads.

## My walkthrough

1. I signed in to [Natas Level 2](http://natas2.natas.labs.overthewire.org/). The page looked almost empty. Instead of assuming there was nothing to inspect, I wanted to see what the browser was requesting behind the scenes.
2. I opened Developer Tools with `F12` (or `Ctrl + Shift + I`), selected **Network**, and reloaded the page.
3. In the request list, I spotted an image called `pixel.png`.

![Network panel showing the pixel.png request](https://github.com/user-attachments/assets/21c74b1c-3e6a-4a4b-aeec-d9187e48c22e)

4. I selected the image request and checked its URL. It was being served from `/files/pixel.png`. That made me wonder whether the same directory contained anything else.
5. I opened the directory itself:

   ```text
   http://natas2.natas.labs.overthewire.org/files/
   ```

![Directory listing showing pixel.png and users.txt](https://github.com/user-attachments/assets/450a99a5-eee1-4f8f-8ff6-2a1ba6264478)

6. The server returned an **Index of /files** page. Alongside `pixel.png`, I saw a file named `users.txt`.
7. I opened that file:

   ```text
   http://natas2.natas.labs.overthewire.org/files/users.txt
   ```

8. The file used a simple `username:password` format. I found the entry for `natas3` and used its password to sign in to [Natas Level 3](http://natas3.natas.labs.overthewire.org/).

> The file contains multiple credentials. I have not reproduced any of them here. Do not upload an unredacted screenshot of `users.txt`.

## What I figured out

The page itself did not reveal much, but its image request gave me a path to follow. The server was also configured to show a directory listing, which exposed the names of files inside `/files/`. One of those files contained credentials and was readable directly over HTTP.

## One important distinction

This was **directory listing**, not directory traversal:

- **Directory listing** shows the contents of a directory.
- **Directory traversal** involves manipulating a path (often with `../`) to try to access files outside the intended directory.

I did not need to use path traversal in this level.

## Security takeaway

A public web directory should not contain credential files. Disable directory indexing when it is unnecessary, keep secrets outside the web root, and protect sensitive resources with server-side access controls. If credentials are exposed, rotate them.

## Learn more

- [Detailed learning notes on Notion](https://app.notion.com/p/440b89fa2de381e98883ee2893835ac8)
- [My GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)
- [Apache documentation — mod_autoindex](https://httpd.apache.org/docs/2.4/mod/mod_autoindex.html)

*Screenshots are embedded in the walkthrough. Any screenshot showing `users.txt` must have every password redacted before publication.*
