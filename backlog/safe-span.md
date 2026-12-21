[← Backlog](../BACKLOG.md)

# One way through, without `unsafe`

`next` and `next_back` in `src/lib.rs` run the same algorithm twice. Each one ends in the
same `unsafe` block (`from_raw_parts` over `offset_from` and `unchecked_add`) with its own
SAFETY comment, and the crate turns on `allow(clippy::cast_sign_loss)` for the cast in it.
The code is sound, but the `unsafe` isn't needed. If `Paragraphs` keeps the input, a safe
slice does the same job:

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
clean, and it gave the same paragraphs as the crate on all 445,817 strings of
[the model test](model-test.md), forward and reversed. On 200,000 paragraphs it was no
slower: within a few percent going forward and about 13% faster going backward. The crate can
then declare `#![forbid(unsafe_code)]` and drop the `allow`.

Drop `size_hint` too. It halves the upper bound that `Lines` reports, but `Lines` reports
none (`(0, None)` on Rust 1.100), so `size_hint` always returns `(0, None)`, which is the
default anyway. No test covers it.
