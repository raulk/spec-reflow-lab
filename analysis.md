# Diff strategy analysis: line churn vs. word-level changes

This repo exists to answer one question: are popular diff tools smart enough to
see through prose reflow noise and surface only the words that actually changed?

## Setup

The four spec files from `ethp2p/ethp2p` are ported to this repo's root.
Three pull requests exercise different scenarios against that baseline:

- **PR #1** (`marco/spec-fmt` → `main`): hard-wraps all prose to 80-char lines
  using rumdl's MD013 rule. This is the reflow PR under evaluation. No semantic
  changes, just reformatting.

- **PR #2** (`word-changes` → `main`): five editorial changes to `001-ethp2p.md`
  applied directly to the original long-line source. No reformatting.

- **PR #3** (`word-changes-on-reflow` → `main`): the identical five changes
  applied on top of the PR #1 reflowed base, with paragraphs re-wrapped to
  simulate running rumdl again after editing.

The five changes are:

| # | Old | New |
|---|-----|-----|
| 1 | `privacy by default` | `strict privacy by default` |
| 2 | `large objects like execution payloads` | `large objects such as execution payloads` |
| 3 | `keeping Ethereum universally accessible everywhere` | `keeping Ethereum accessible everywhere` |
| 4 | `is the primary transport:` | `is our primary transport:` |
| 5 | `without top-down orchestration` | `without centralized orchestration` |

## Baseline: how much noise does reflow add?

```
PR #1 (reflow only):   001-ethp2p.md | 173 insertions(+), 27 deletions(-)
PR #2 (word changes on long lines):   5 insertions(+),   5 deletions(-)
PR #3 (word changes on reflowed):    26 insertions(+),  25 deletions(-)
```

The same five semantic changes produce **5 ± lines** on the long-line base
and **51 ± lines** on the reflowed base — a ~10x inflation. Two of the five
changes (1 and 4) don't cascade because the changed word didn't land near an
80-char boundary; the other three (2, 3, 5) each reflow their full paragraph.

---

## Strategy-by-strategy results

All commands run against `001-ethp2p.md` only. `PR2` = word-changes vs main;
`PR3` = word-changes-on-reflow vs marco/spec-fmt (same base, isolated word diff).

---

### `git diff` (Myers, default)

```
PR2: 3 hunks, 5 lines changed
PR3: 3 hunks, 51 lines changed
```

Myers is the default LCS algorithm. It operates on lines and is entirely
unaware of word boundaries. The three algorithms git offers (myers, patience,
histogram) produce **identical output** for this workload — all three are
line-oriented and none can see through reflow.

**PR2 hunk (change 2 — "like" → "such as"):**
```diff
-ethp2p replaces generic sequential store-and-forward propagation with object-specific broadcast. For large objects like execution payloads, we adopt [...]
+ethp2p replaces generic sequential store-and-forward propagation with object-specific broadcast. For large objects such as execution payloads, we adopt [...]
```
One line changed. Change is obvious.

**PR3 hunk (same change on reflowed base):**
```diff
-object-specific broadcast. For large objects like execution payloads, we adopt
-erasure-coded broadcast; for smaller objects (e.g. attestations), we design
-specialized broadcast strategies that leverage the inherent properties of the
-data. We replace reactive peering with duty-aware proactive connections, full
-network awareness, and rapid session resumption. We leverage the full potential
-of QUIC standards to saturate network links and maximize Ethereum's goodput. We
-thread the fine needle between latency and anonymity to boost network privacy.
-We grease the critical path per-slot by prioritizing network flows, shaping
-traffic, and coordinating bandwidth between the consensus and execution layers.
+object-specific broadcast. For large objects such as execution payloads, we
+adopt erasure-coded broadcast; for smaller objects (e.g. attestations), we
+design specialized broadcast strategies that leverage the inherent properties of
+the data. We replace reactive peering with duty-aware proactive connections,
+full network awareness, and rapid session resumption. We leverage the full
+potential of QUIC standards to saturate network links and maximize Ethereum's
+goodput. We thread the fine needle between latency and anonymity to boost
+network privacy. We grease the critical path per-slot by prioritizing network
+flows, shaping traffic, and coordinating bandwidth between the consensus and
+execution layers.
```
Nine old lines and ten new lines for a one-word change. The actual edit
(`like` → `such as`) is buried in the first pair. The remaining 8+9 lines are
pure reflow noise.

**Verdict:** Line algorithms are blind to reflow. Patience and histogram offer
no improvement for prose.

---

### `git diff --diff-algorithm=patience` and `--diff-algorithm=histogram`

Both produce output byte-for-byte identical to Myers for this workload.
Patience tries to find unique lines as anchors; histogram is a refinement
of patience. Neither helps when the "unique lines" are arbitrary 80-char
wrappings of prose — there are few stable anchors to exploit.

**Verdict:** Same as Myers. No benefit for prose reflow.

---

### `git diff --word-diff=plain`

```
PR2: 5 inline annotations, entire diff fits in 10 visual lines
PR3: 5 inline annotations, paragraph context visible, no duplication
```

`--word-diff` changes the unit of comparison from lines to words. Git first
identifies the changed hunk (still line-based), then renders old and new
together with word-level `[-removed-]` and `{+added+}` markers.

**PR2 (change 2):**
```diff
ethp2p replaces generic sequential store-and-forward propagation with object-specific broadcast. For large objects [-like-]{+such as+} execution payloads, we adopt [...]
```

**PR3 (change 2 — same semantic change through reflow):**
```diff
ethp2p replaces generic sequential store-and-forward propagation with
object-specific broadcast. For large objects [-like-]{+such as+} execution payloads, we
adopt erasure-coded broadcast; for smaller objects (e.g. attestations), we
design specialized broadcast strategies that leverage the inherent properties of
[...]
```

The actual edit is still pinpointed. The surrounding lines are shown as
context (no `+`/`-` prefix) rather than as dueling blocks, so the paragraph
is rendered once instead of twice. Reflow churn is still visible — the line
boundaries around the change are different — but the signal-to-noise ratio is
dramatically better than line-level diffs.

**Verdict:** The most useful terminal strategy for prose. Correctly isolates
the changed word in both PR2 and PR3. Remaining noise is visual (different
line breaks in context) not semantic.

---

### `git diff --word-diff=porcelain`

Same semantics as `--word-diff=plain` but each token is on its own line with
a prefix (`~` for line boundaries, space for unchanged tokens, `+`/`-` for
changed tokens). Useful for machine parsing; harder to read for humans.

---

### `delta` (default)

delta renders old lines above new lines with ANSI intraline highlighting
(the changed characters are colored within each line pair). Without
`--word-diff-regex`, it is still fundamentally line-oriented.

**PR2:** Clean. Each changed long line is shown as a pair (old/new) with the
changed word highlighted in color. Five compact pairs.

**PR3:** delta shows the full paragraph block old above new. Even with intraline
highlighting identifying the one changed word, the reader must visually scan
9+10 lines to confirm nothing else changed. The coloring helps, but the block
is large.

**Verdict:** Better than plain `git diff` (intraline highlighting is genuinely
useful) but the paragraph-sized blocks in PR3 are still fatiguing to review.

---

### `delta --word-diff-regex='[[:alnum:]_]+|[^[:space:]]'`

This tells delta to apply its intraline highlighting at word granularity
rather than character granularity. The structural output is the same (old
paragraph block above new paragraph block for PR3), but the highlight regions
are word-sized rather than character-sized, which is slightly easier to spot.

**Verdict:** Marginally better than delta default for prose diffs. Still shows
the paragraph twice in PR3. The key limitation is structural — delta inherits
the line-level hunk from git and renders it; it does not collapse reflow noise
before rendering.

---

## GitHub implications

GitHub's web diff uses Myers line diffs with intraline character highlighting,
similar to delta's default behavior but without configurable word-diff-regex.

For PR #2 (long-line base), GitHub shows a clean, reviewable diff: five pairs
of lines, changed word clearly highlighted in each. Inline suggestions work
perfectly — you can suggest a word change on a single line.

For PR #3 (reflowed base), GitHub shows 51 line changes. The actual word
changes are visually identifiable via intraline highlighting, but:

1. The paragraph blocks are large and visually fatiguing.
2. Inline suggestions target full lines; suggesting a word fix on a reflowed
   line requires the reviewer to re-wrap the surrounding context manually.
3. Review comments anchored to line numbers in a reflowed PR become misaligned
   if further reflowing occurs — a persistent review debt.
4. The PR statistics (51 ± lines changed) misrepresent the size of the edit,
   which can influence review prioritization.

---

## Summary

| Strategy | PR2 readability | PR3 readability | Sees through reflow? |
|---|---|---|---|
| Myers / patience / histogram | Excellent | Poor — 51 lines for 5 words | No |
| `--word-diff=plain` | Excellent | Good — words highlighted, one copy | Partially |
| delta default | Excellent | Fair — large blocks, word highlighted | No |
| delta + `--word-diff-regex` | Excellent | Fair — same structure, better highlight | No |
| GitHub web diff | Excellent | Poor — same as Myers + inline suggest broken | No |

`--word-diff=plain` is the only strategy tested that meaningfully reduces
noise for PR3. It still shows the changed line boundaries in context, but it
renders the paragraph once (not twice) and places the actual edit inline.

No strategy tested is completely immune to reflow: all of them show the
different line boundaries when a paragraph re-wraps. The difference is whether
the changed words are surfaced clearly (`--word-diff`) or buried in a wall of
`+`/`-` lines (everything else).

The argument for keeping prose in long lines is simple: line-level diffs stay
line-level diffs. Every tool in this table handles PR2 well. None handles PR3
as well as PR2.
