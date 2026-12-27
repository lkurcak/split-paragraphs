[← Backlog](../BACKLOG.md)

# One way through, without `unsafe`

`next` and `next_back` in `src/lib.rs` run the same algorithm twice. Each one ends in the
same `unsafe` block (`from_raw_parts` over `offset_from` and `unchecked_add`) with its own
SAFETY comment, and the crate turns on `allow(clippy::cast_sign_loss)` for the cast in it.

## What's wrong with it

The slice starts from `first_non_empty_line.as_ptr()`, a pointer that came from a reference to
that line alone, and reads on past the line's end. Under Stacked Borrows, the aliasing rules
Miri checks by default, that's undefined behavior for any paragraph of two lines or more, from
`next` and `next_back` alike:

```text
Undefined Behavior: trying to retag from <132128> for SharedReadOnly permission at
alloc39908[0x3], but that tag does not exist in the borrow stack for this location
```

On 27 Dec, 5 of the 12 tests in `tests/tests.rs` failed this way under `cargo miri test`
(nightly of 26 Dec), `readme` among them. A user who runs Miri on their own code hits it too.
Miri calls these rules experimental, and the newer ones (`-Zmiri-tree-borrows`) accept the
code. No wrong result has been seen from a real build. The SAFETY comments cover only the order
of the lines and UTF-8, not this.

## The safe version

If `Paragraphs` keeps the input, a safe slice does the same job:

```rust
fn span(&self, first: &str, last: &str) -> &'a str {
    let base = self.text.as_ptr().addr();
    let start = first.as_ptr().addr() - base;
    let end = last.as_ptr().addr() - base + last.len();
    &self.text[start..end]
}
```

The loops in `next` shrink to two iterator calls:

```rust
let first = self.lines.find(|l| !is_blank(l))?;
let last = self.lines.by_ref().take_while(|l| !is_blank(l)).last().unwrap_or(first);
```

`next_back` uses `rfind` and a loop. `is_blank` is `trim_start().is_empty()`: it stops at
the first non-whitespace character, while `trim()` also scans back from the end.

On 21 Dec this ran in a scratch crate with `#[inline]`, as the crate has it, and with
`#![forbid(unsafe_code)]` and clippy's `all`, `pedantic` and `nursery` set to deny. It was
clean, and on 200,000 paragraphs it was no slower: within a few percent going forward and about
13% faster going backward. On 27 Dec it passed today's tests and
[the model test](model-test.md), and Miri accepted it under the default rules (all of today's
tests but the slow `test_double_ended_iterator`, and the model test on up to 3 pieces). The
crate can then declare `#![forbid(unsafe_code)]` and drop the `allow`, and needs no Miri in CI.

Drop `size_hint` too. It halves the upper bound that `Lines` reports, but `Lines` reports
none (`(0, None)` on Rust 1.100), so `size_hint` always returns `(0, None)`, which is the
default anyway. No test covers it.
