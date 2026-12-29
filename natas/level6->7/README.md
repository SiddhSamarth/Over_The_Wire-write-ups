# Natas Level 6 → 7

**Status:** Investigation in progress.

## Initial observation

The page presents an **Input secret** field, a **Submit** button, and a **View sourcecode** link.

![Natas Level 6 initial page](./initial-page.webp)

I have not recorded the solution or any level credentials here. This is the starting point for the investigation.

## Concepts to understand

- **HTML forms:** how a browser submits user input to a server.
- **GET vs POST:** how submitted values can be carried in an HTTP request.
- **PHP superglobals:** how PHP accesses request parameters through `$_GET` and `$_POST`.
- **Control flow:** how `if` statements decide which branch executes.
- **String comparison:** how submitted input is compared with an expected value.
- **`include()` and `require()`:** how PHP loads and evaluates code from another file.
- **Secret management:** how applications should store and protect sensitive values.

## Investigation plan

1. Read the provided source code and understand its execution flow.
2. Trace how the submitted form value reaches the PHP code.
3. Follow the condition that decides whether the input is accepted.
4. Trace where the expected value is defined and how it becomes available to the application.
5. Verify the behavior in the authorized lab and document the evidence without publishing the credential.

## Why this approach?

I want to follow the data through the application:

`Form input → PHP variable → comparison → application response`

Then I can understand where the expected secret comes from, instead of guessing values or changing requests without a hypothesis.

## Security takeaway

Secrets should not be exposed in public source code or publicly accessible configuration files. Keep sensitive values outside the web root where possible, restrict file permissions, and enforce access checks server-side.

## Progress

- [x] Inspect the initial challenge page.
- [ ] Review the supplied source code.
- [ ] Explain the form and PHP execution flow.
- [ ] Verify the expected behavior.
- [ ] Complete the write-up and add sanitized evidence.

## References

- [OverTheWire — Natas](https://overthewire.org/wargames/natas/)
- [PHP — Forms and user input](https://www.php.net/manual/en/tutorial.forms.php)
- [PHP — include](https://www.php.net/manual/en/function.include.php)
- [Detailed learning notes on Notion](https://app.notion.com/p/445b89fa2de381ab9e1de5453b1c6eec)

---

*Only authorized lab material belongs here. Never publish passwords, tokens, session cookies, or unredacted screenshots.*
