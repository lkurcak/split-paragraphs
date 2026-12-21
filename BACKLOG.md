# Backlog

## Now

## Later

- [Test every short string against a model](backlog/model-test.md), with every order of
  `next` and `next_back`. No test runs `next_back` to the end, so a `next_back` that yields
  `Some("")` there passes them all.
- [One way through, without `unsafe`](backlog/safe-span.md): `next` and `next_back` each
  carry a copy of the same pointer arithmetic, which a safe slice does as fast, and
  `size_hint` always returns `(0, None)`. Do it after the model test.
- Light: `Cargo.toml`'s `repository` and the README link to github.com/lubomirkurcak, the
  account's old name, which anyone can register now. The README's badges name workflows that
  #8 deleted, and GitHub still shows them as passing. Point everything at lkurcak, with one
  badge for CI.
- Light: the crate docs define a paragraph as "non-empty lines" separated by "blank lines",
  but a line of spaces separates paragraphs too, as the trait docs say. Doctest the README
  (`#[cfg(doctest)]`, `include_str!`) in place of the `readme` test, its hand copy.
- Light: the package ships `CLAUDE.md`, `BACKLOG.md`, `backlog/` and `.github/`
  (`cargo package --list`). Leave them out with `exclude`. gud and folktime ship theirs too,
  so this is worth a forge check (forge-config's backlog).
- Paragraphs from a `BufRead`, as
  [`BufRead::lines`](https://doc.rust-lang.org/std/io/trait.BufRead.html#method.lines) gives its
  lines, behind a `std` feature since the crate is `no_std` (was #1).

## Done

- A review of split-paragraphs, which left five findings under Later.
