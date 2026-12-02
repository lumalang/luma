# Security

## Reporting a problem

If you find a problem that could put Luma's users at risk, please **don't open
a public issue**. Report it privately instead:

**[Report a vulnerability](https://github.com/lumalang/luma/security/advisories/new)**

Only you and Luma's maintainers can see the report. Please include:

- the Luma version (the first line of `luma help`) and your system,
- what the problem is and what an attacker could do with it,
- the smallest program or steps that show it.

We'll answer, work on a fix with you, and credit you when it's released, if you
wish.

## What counts

For example:

- TLS and certificate checks in `http`, `tcp` and the HTTPS server
- `luma get`: what it downloads and where it writes
- `luma run -sandbox`, as the playground uses it: a program that reaches files,
  the network or other programs
- built programs: memory safety, or behaviour that differs from `luma run` in a
  way that could be exploited
- the official mods in [Awesome Luma](https://github.com/lumalang/awesome-luma)

## Supported versions

| Version | Supported |
|---|---|
| 0.2.x | yes |
| 0.1.x | no |
