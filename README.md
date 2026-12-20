# Learning Rust

[![Rust](https://img.shields.io/badge/Rust-1.80+-orange?logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Status](https://img.shields.io/badge/status-in%20progress-success)](#goal)
[![Editor](https://img.shields.io/badge/notes-learning%20in%20public-blue)](#about)

A stack of Rust exercises, half-finished experiments, and small projects. The ones that fail to compile stay here too. That is usually the part worth keeping.

## Contents

- [About](#about)
- [What you'll find here](#what-youll-find-here)
- [Layout](#layout)
- [Running something](#running-something)
- [Goal](#goal)

## About

This is my record of learning Rust, not a cleaned-up tutorial. Code, compiler errors, and the fix that finally made sense all live next to each other. If a file only exists because I wanted to see why the borrow checker refused it, it still belongs in the repo.

## What you'll find here

- Short exercises while the basics are still clumsy: bindings, types, and operators
- Control flow, with `match` doing the work a long `else if` chain usually does
- Functions, and the difference between a statement and an expression
- Arrays, slices, and `Vec` once a plain loop is not enough
- Ownership, borrowing, and lifetimes, written out instead of hoped past
- Structs, enums, `Option`, and `Result`
- Traits, modules, and how a crate is split across files
- Experiments and small projects after a concept actually sticks

## Layout

```text
.
├── exercises/      # one folder per topic, small programs
├── experiments/    # throwaway code, including the versions that don't compile
├── projects/       # slightly bigger programs, still mine
└── notes/          # what broke, and what I had wrong
