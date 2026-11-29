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

## Usage

```bash
# List all installed packages with versions
sigmaos-expac '%n %v' --installed

# Query repository packages
sigmaos-expac '%n %v %d' --repo core

# Custom format with dependencies
sigmaos-expac '%n\t%v\t%l' --installed
```

## Format Specifiers

| Specifier | Description |
|-----------|-------------|
| `%n` | Package name |
| `%v` | Package version |
| `%r` | Package release |
| `%d` | Description |
| `%l` | License |
| `%a` | Architecture |
| `%D` | Dependencies |
| `%o` | Origin repo |

## See Also

- [SigmaOS-pacman](https://github.com/AaryanSinghChauhan09/SigmaOS-pacman) - Pacman wrapper
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) - Package solver
- [SigmaOS-pkgfile](https://github.com/AaryanSinghChauhan09/SigmaOS-pkgfile) - File-to-package lookup
