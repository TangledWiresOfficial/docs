# JavaScript/TypeScript Style Guide

JavaScript and TypeScript code should be formatted using [Prettier](https://prettier.io/) with its default settings.

You should also use CI to check the formatting of incoming code. GitHub Actions example:
```yaml
name: Check formatting

on:
  push:
    branches: ["**"]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install
      - run: npx prettier . --check
```
