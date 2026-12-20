# Security Policy

This repository is a maintained fork of [Mrnt/OctoPrint-FlashForge](https://github.com/Mrnt/OctoPrint-FlashForge),
which is no longer developed upstream. The fork is kept working with current OctoPrint releases on a best-effort,
volunteer basis.

## Supported Versions

Only the latest state of the `master` branch of this fork receives security fixes. Releases published by the
original upstream project (0.2.6 and earlier) are not supported here.

| Version                        | Supported |
|--------------------------------|-----------|
| `master` (this fork)           | Yes       |
| 0.2.6 and older (upstream)     | No        |

## Reporting a Vulnerability

**Please do not report security issues through public GitHub issues, pull requests or discussions.**

Report vulnerabilities privately via GitHub's
[private vulnerability reporting](https://github.com/HIP70890/OctoPrint-FlashForge/security/advisories/new)
("Security" tab → "Report a vulnerability").

Please include, as far as possible:

- a description of the issue and its impact,
- steps to reproduce or a proof of concept,
- the affected commit or version, the OctoPrint and Python version, and the printer model and firmware,
- any suggested fix or mitigation.

Reports in English or German are welcome.

## What to Expect

This fork is maintained by a single person in their spare time, so there are no guaranteed response times.
As a guideline:

- acknowledgement of your report within about 14 days,
- an initial assessment and, if the report is accepted, a plan for a fix after that,
- coordinated disclosure: a GitHub Security Advisory is published once a fix is available on `master`.
  Reporters are credited in the advisory unless they prefer otherwise.

If a vulnerability also affects OctoPrint itself, please report it to the
[OctoPrint project](https://github.com/OctoPrint/OctoPrint) as well, following its security policy.

## Scope

In scope is the code of this plugin (`octoprint_flashforge/`), for example:

- handling of commands, G-code and files sent to the printer over USB,
- the plugin's settings, templates and JavaScript in the OctoPrint web interface (e.g. injection or XSS).

Out of scope:

- vulnerabilities in OctoPrint, its bundled plugins, Python or the operating system (report those upstream),
- vulnerabilities in FlashForge or Dremel printer firmware,
- issues that require an attacker who already has administrative access to OctoPrint or the host,
- risks of exposing OctoPrint directly to the internet; OctoPrint should only be reachable from a trusted network
  or through a secure remote access solution, as recommended by the OctoPrint documentation.

## Safety Note

This plugin controls heaters and motors of a 3D printer. Bugs that cause unsafe printer behaviour (for example
ignored temperature limits or failing emergency stop) are treated with the same priority as security issues and
may be reported the same way.
