# Backlog

## Now

## Later

- [One way through, without `unsafe`](backlog/safe-span.md): Miri calls every paragraph of two
  lines or more undefined behavior, as its slice grows out of the first line's pointer. A safe
  slice is as fast, and `next` and `next_back` can share it.
- [Test every short string against a model](backlog/model-test.md), with every order of
  `next` and `next_back`. No test runs `next_back` to the end, so a `next_back` that yields
  `Some("")` there passes them all.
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
- Release 1.0.1 once the `unsafe`, the links and the `exclude` above are done, as crates.io shows
  1.0.0's until then: bump the version, then push the tag `v1.0.1`. The owner hasn't said who
  decides on releases here (they have for folktime and tend), so ask first.
- Paragraphs from a `BufRead`, as
  [`BufRead::lines`](https://doc.rust-lang.org/std/io/trait.BufRead.html#method.lines) gives its
  lines, behind a `std` feature since the crate is `no_std` (was #1).

## Done

- A second review of split-paragraphs, which left one new finding (a release) and corrected
  another: the `unsafe` isn't sound by Miri's default rules, so it goes first.
- A review of split-paragraphs, which left five findings under Later.
