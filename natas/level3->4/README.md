# Natas Level 3 → 4

**Goal:** Find the next level's password by following a clue in the page.

## My walkthrough

1. I signed in to [Natas Level 3](http://natas3.natas.labs.overthewire.org/). Just like the previous level, the page looked almost empty, so I opened Developer Tools and went to **Elements**.
2. I expanded the `body` element and inspected the main content area. There was an HTML comment saying, in effect, that there were no more information leaks—not even Google would find anything.
<img width="1600" height="825" alt="image" src="https://github.com/user-attachments/assets/4b2ad75e-6a2c-41fd-bcb9-c4902e29950a" />

5. That line made me stop and think: *How does Google discover pages in the first place?* Search engines use crawlers, and websites can publish crawler instructions in a file called `robots.txt`. That was the next place I decided to check.
6. I opened:

   ```text
   http://natas3.natas.labs.overthewire.org/robots.txt
   ```
<img width="1920" height="392" alt="image" src="https://github.com/user-attachments/assets/78d7939a-baa6-4b72-a4d3-459fcfaf16c5" />


7. The file contained:

   ```text
   User-agent: *
   Disallow: /s3cr3t/
   ```

8. The `Disallow` line gave me a path I had not seen on the page: `/s3cr3t/`. I opened it directly:

   ```text
   http://natas3.natas.labs.overthewire.org/s3cr3t/
   ```
<img width="1600" height="326" alt="image" src="https://github.com/user-attachments/assets/fc19aa81-209d-42c8-bd90-9834c75cf2c7" />

   

7. The directory listing showed a `users.txt` file. I opened it, found the entry for `natas4`, and used that credential to continue to [Natas Level 4](http://natas4.natas.labs.overthewire.org/).

> I have intentionally left the password out. Do not publish the user file or screenshots that show its contents without redacting every credential.

## What clicked for me

The HTML comment did not give me the path directly. It pushed me to think about how search engines discover content. That connection led me to `robots.txt`, and the file revealed a directory that was not linked from the page.

The important detail is that **robots.txt is not access control**. It gives cooperative crawlers instructions about what they should avoid crawling. It does not block a person from requesting the listed path directly.

## Security takeaway

Do not use `robots.txt` to hide confidential paths. Keep sensitive files outside the public web root and protect them with server-side authentication and authorization. A path being obscure—or disallowed for crawlers—does not make it private.

## Screenshots

I embed screenshots directly beside the step they support. Before publishing, I check that no password or other sensitive value is visible.

## Learn more

- [Detailed learning notes on Notion](https://app.notion.com/p/440b89fa2de381fa8db3ee097a76ba8f)
- [My GitHub profile / portfolio](https://github.com/SiddhSamarth)
- [OverTheWire Natas](https://overthewire.org/wargames/natas/)
- [Google — robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro)
- [RFC 9309 — Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309)
