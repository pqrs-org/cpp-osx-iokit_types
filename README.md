[![Build Status](https://github.com/pqrs-org/cpp-osx-iokit_types/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-iokit_types/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-iokit_types/blob/main/LICENSE.md)

# cpp-osx-iokit_types

IOKit type definitions.

## Requirements

cpp-osx-iokit_types depends the following classes.

- [pqrs::hid](https://github.com/pqrs-org/cpp-hid)
- [type_safe](https://github.com/foonathan/type_safe)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
