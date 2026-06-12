# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A beginner Ruby homework repository containing standalone script exercises organized by lesson. No build system, dependency manager, or test framework is used.

## Running Code

Execute any script directly with Ruby:

```bash
ruby lesson1/hello.rb
ruby lesson1/if.rb
ruby lesson02/to_a.rb
```

## Repository Structure

Exercises are grouped into numbered lesson directories (`lesson1/`, `lesson02/`, etc.). Each file is a self-contained Ruby script demonstrating a single language concept.

## Known Issues

`lesson1/each.rb` has a syntax error on line 1 — a pipe character is missing before `do`:

```ruby
# broken
(1..5).each  |do |i|

# correct
(1..5).each do |i|
```

## Conventions

- **Commit messages** are written in Russian (e.g., `Задание 2.1` = Assignment 2.1).
- **Lesson directories** use a mix of formats (`lesson1`, `lesson02`) — follow the existing style when adding new lessons.
- **Filenames** match the Ruby method or concept being demonstrated (e.g., `to_a.rb`, `each.rb`).
