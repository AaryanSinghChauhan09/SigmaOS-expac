# SigmaOS-expac

Package query tool for SigmaOS, inspired by Arch Linux `expac`.

## Overview

`sigmaos-expac` extracts information from package databases using custom format strings. It provides scriptable output for automation and integration with other SigmaOS tools.

## Features

- **Custom formatting**: Extract specific package fields with format specifiers
- **Database querying**: Query installed or available packages
- **Scriptable output**: Designed for scripting and automation
- **Flexible filters**: Filter by repo, arch, or other criteria

## Installation

```bash
./tools-sigmaos.sh install
```

## Commands

`sigmaos-expac` — Package query tool.

- `query/format/list`

## What's next

- Declared next milestone: Integration with sigmaos-pm dispatcher
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector & registry
- [SigmaOS-meta](https://github.com/AaryanSinghChauhan09/SigmaOS-meta) — fleet status & agent guide
- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — bootable images + installers
- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) — Universal Pacman wrapper for SigmaOS. Delegates to the system's pacman while tracking installs in the SigmaOS solver DB. Supports install, remove, and search actions. Generates /etc/pacman.d/sigmaos.conf with core/extra mirrors if needed.
