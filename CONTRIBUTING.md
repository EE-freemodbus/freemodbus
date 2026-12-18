# Contributing to FreeModbus

Thank you for your interest in improving FreeModbus!

This repository is maintained by Embedded Experts GmbH. FreeModbus is in
**maintenance mode**: we welcome bug fixes, security fixes and portability
fixes. Larger new features may not be accepted. If in doubt, please open an
issue to discuss your idea before investing time in a pull request.

## Reporting bugs

Please open a GitHub issue and include:

- the FreeModbus version or commit you are using,
- the mode (RTU, ASCII or TCP) and the port/platform,
- a description of the problem and, if possible, the Modbus frames
  (request/response) that trigger it.

## Reporting security issues

Please **do not** open a public issue for security vulnerabilities (e.g.
buffer overflows triggered by malformed frames). Instead, use GitHub's
private vulnerability reporting ("Security" tab → "Report a vulnerability").
We will coordinate a fix and disclosure with you.

## Submitting changes

1. Fork the repository and create a branch for your change.
2. Keep each pull request focused on one topic. Separate unrelated fixes.
3. Write a clear commit message: a short summary line, a blank line, then a
   description of *what* changed and *why*.
4. Sign off every commit (see below).
5. Open a pull request against `master`.

### Coding style

Please follow the style of the surrounding code:

- 4 spaces for indentation, no tabs.
- Spaces inside parentheses: `eMBRTUInit( ucSlaveAddress, ucPort )`.
- Function return type on its own line, opening braces on their own line.
- Hungarian-style prefixes for variables and functions as used throughout
  the code (`uc`, `us`, `ul`, `puc`, `e`, `x`, `v`, ...).
- Use the types from `port.h` (`UCHAR`, `USHORT`, `ULONG`, `BOOL`, ...).
- Keep the core stack (`modbus/`) free of platform-specific code; that
  belongs in a port under `demo/`.

## Licensing of contributions

FreeModbus does not use a Contributor License Agreement. Instead,
contributions are accepted under the **same license as the file they
modify** ("inbound = outbound"):

| Part of the repository           | License                           |
|----------------------------------|-----------------------------------|
| `modbus/` (the protocol stack)   | BSD 3-Clause (see `bsd.txt`)      |
| `demo/*/port/` and demo code     | LGPL, unless the file says otherwise (see `lgpl.txt`) |
| Third-party code in `demo/` (e.g. FreeRTOS, vendor libraries) | as stated in each file |

New files should use the license of the directory they are added to and
carry the corresponding license header. Please do not submit changes to
bundled third-party code here unless they are needed for the demo to work;
fix those upstream instead.

You keep the copyright of your contribution. If your change is substantial,
you may add your own copyright line to the header of the files you modify,
for example:

```
 * Copyright (c) 2006-2018 Christian Walter <cwalter@embedded-solutions.at>
 * Copyright (c) 2026 Your Name <you@example.com>
```

Please never remove or change existing copyright notices.

### Developer Certificate of Origin (DCO)

To confirm that you have the right to submit your contribution under the
license above, every commit must be signed off according to the
[Developer Certificate of Origin 1.1](https://developercertificate.org/).
In short, by signing off you certify that you wrote the code, or otherwise
have the right to submit it under the project's open-source license.

Sign off by adding a line like this to each commit message:

```
Signed-off-by: Your Name <you@example.com>
```

Git does this for you with `git commit -s`. To sign off commits you have
already made, use `git commit --amend -s` (last commit) or
`git rebase --signoff master` (all commits of your branch), then force-push
your branch. Alternatively, you can push an additional signed-off commit to
your branch that states that you apply your sign-off retroactively to the
earlier commits; the DCO check on the pull request explains how.

The name and email must be real; use the same identity as the commit
author. A GitHub noreply address is acceptable. Pull requests without a
sign-off on every commit cannot be merged.

## Attribution

Your authorship is preserved in the git history. If a maintainer needs to
rework your change before merging, you will be kept as the author or
credited with a `Co-authored-by:` trailer.
