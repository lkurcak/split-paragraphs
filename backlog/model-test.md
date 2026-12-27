[← Backlog](../BACKLOG.md)

# Test every short string against a model

The tests use strings picked by hand. `test_double_ended_iterator` tries `next` and
`next_back` in all 2¹³ orders, but on one text, and it stops after the 13th paragraph without
checking for `None`. No other test calls `next_back`, not even through `rev()`. So a
`next_back` that yields `Some("")` instead of `None` once the lines run out passes all 12
tests and 3 doctests. This was tried on a copy on 21 Dec, changing
`let line = self.lines.next_back()?;` alone.

A test that catches this would also guard [the safe slice](safe-span.md), whichever of the two
goes in first: both versions pass it. It needs three parts:

- A model built from byte ranges: cut lines the way `str::lines` does, then take each run of
  lines that hold a non-whitespace character (`char::is_whitespace`) from the start of its
  first line to the end of its last line, sliced from the input.
- Every string of up to 7 pieces over `a`, space, `\n`, `\r`, `\r\n`, U+2028 and `é`: 850,136
  strings, counting `\r` then `\n` and `\r\n` as one.
- For each string, every mix of `next` and `next_back` up to the last paragraph, comparing with
  the model, then `None` from both ends, in either order: 1,770,098 mixes.
  Also check that each paragraph points into the input (it's a slice, not a copy).

```rust
fn model(text: &str) -> Vec<&str> {
    let mut lines = Vec::new();
    let mut start = 0;
    for piece in text.split_inclusive('\n') {
        let mut end = start + piece.len();
        if piece.ends_with('\n') {
            end -= 1;
            if piece.ends_with("\r\n") {
                end -= 1;
            }
        }
        lines.push((start, end));
        start += piece.len();
    }
    let mut out = Vec::new();
    let mut run: Option<(usize, usize)> = None;
    for (s, e) in lines {
        if text[s..e].chars().all(char::is_whitespace) {
            if let Some((a, b)) = run.take() {
                out.push(&text[a..b]);
            }
        } else {
            run = Some((run.map_or(s, |r| r.0), e));
        }
    }
    if let Some((a, b)) = run {
        out.push(&text[a..b]);
    }
    out
}
```

A version of this test took 3.3 s in a debug build on 27 Dec. The crate as it stands passed it,
and the version with the `next_back` change above failed it right away. Add it next to the existing
tests rather than replacing them: `line4` and `TEXT` cover each Unicode whitespace character,
and a small alphabet can't include them all.
