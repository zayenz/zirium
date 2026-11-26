# Semantic diff

Zirium compares two complete semantic MLIR documents with `--diff`:

```sh
zirium --diff before.mlir after.mlir
zirium --diff before.mlir after.mlir 'filter(changed("operands")) | json'
zirium --diff before.mlir after.mlir -f report.zirium
```

The paths are adjacent and ordered before, then after. Either may be `-`, but
not both. With no program Zirium prints a human report. A successful comparison
exits 0 whether or not changes exist.

## Comparison contract

The comparison ignores whitespace, comments, SSA names, block labels, and
operation-attached locations by default. `--diff-locations` includes the latter.
It compares operation fields, ordered SSA connections, successors, regions,
and relative sibling order. It does not prove computational equivalence or
recognize dialect-specific rewrites.

Reordering two distinguishable sibling operations is therefore a change even
when they are independent: both records are marked moved. Semantic diff
describes represented structure and dataflow, not freedom to reschedule
operations.

Each operation produces at most one `added`, `removed`, `modified`, or `moved`
record. A modified operation that moved stays `modified` with `moved = true`.
Records follow after-document structural preorder, then before-side removals.

Resource-backed attributes and trailing file metadata are rejected because
their external payload is not represented completely. Opaque and wide values
are compared byte-for-byte.

## Queries and output

Diff programs start with change records. `change("added")`,
`change("removed")`, `change("modified")`, and `change("moved")` select change
kinds; `changed("attributes")`, `changed("operands")`, and the other field
names select direct changes. Ordinary predicates inspect the after endpoint
when present and otherwise the before endpoint.

`before` and `after` project change records to operations in the corresponding
document, dropping records that lack that endpoint. Projected operation
selections use the normal MLIR printer. Diff programs are read-only.

Diff `filter` and `root` use the shared predicate reader, where a named
argument or `_` refers to the current change or side-owned operation:

```zirql
filter(c => changed("attributes") and length(c | names) > 0) |
after | root(p => op("builtin.module") and one(_ | names) == "builtin.module") | names
```

`root` tests each ancestor candidate in its projected document. Saved bindings
are visible inside predicates, native leaves keep their change/before/after
meanings, and pure shared expressions draw from the same cumulative budget.
Change predicates reject operation streams, including empty ones. Operations
and changes expose no record or list fields; project fields explicitly with
native stages. Diff programs accept shared pattern `let` bindings, required
scalar parameters, and named pure functions. Functions take all arguments
explicitly and cannot capture saved bindings, program parameters, document
labels, or the ambient change stream. Native `match` capture clauses are not
available in diff mode.

After projection to `before` or `after`, `users`, `defs`, `parent`, `children`,
`root`, `subtree`, `slice`, `closure`, and `reachable` inspect that document.
`fixpoint(...)` runs on projected operations and must stay on the same side.
`where_exists(relation)` keeps changes or projected operations whose pure
singleton-relative relation is nonempty, preserving order, duplicates, and side
ownership. The relation is checked even on empty input and must return the same
native kind and projected side; explicit `input` resets to the full change
stream, so a relation that projects the opposite side is rejected, and nested
errors propagate.

```sh
zirium --diff examples/cli/diff-before.mlir examples/cli/diff-after.mlir \
  'after | where_exists(users) | names'
```

Rust callers write `changed_ops.where_exists(&diff_op_input().users())`.
`--strict` makes `reachable` reject operations whose reference semantics are
unknown.

Change and projected-operation streams support `unique`, bounds, reversal, set
operators, `sort_by(...)`, keyed extrema, and `map_by(...)`. `names`, `attr`,
`result_types`, and `operand_types` produce value streams that support
`unique`, `sort`, extrema, `tally`, JSON, and Markdown. `tally` also accepts
change and operation streams directly, keeping comparison ownership and source
side until rendering and supporting dictionary continuations:

```zirql
hist = after | tally;
hist | reverse | head(1) | sort_by(value) | json
```

A before-side key and an after-side key stay distinct even when their operation
names match; project `names` explicitly when you want to count by spelling. See
the shared [unique and tally reference](https://zayenz.se/zirql/guides/library-pipelines/#unique).
Nested expressions start from the current record or selection, while explicit
`input` resets to all changes.

Native captures and `paths(...)` are not available in diff mode, even after
`before` or `after`; a path request fails with a located error, and no
traversal crosses document sides implicitly.

Text programs and typed builders share one diff host backed by Zirql's
statement, expression, predicate, and collection execution. Nested fixed-point
bodies, selectors, and navigation draw from the same work, item, and nesting
limits. Diff selections follow the shared
[native set operators](https://zayenz.se/zirql/guides/library-native/#native-set-operators),
[collection stages](https://zayenz.se/zirql/guides/library-pipelines/), and
[ordering](https://zayenz.se/zirql/guides/library-ordering/). Dictionary
sorting, reversal, and bounds preserve dictionary kind across saved, nested,
and JSON results, while navigation keeps its domain order. Native identity
includes comparison ownership and before/after side rather than rendered
descriptors.

Diff dictionaries use Zirql's shared schema and entry admission: retained
schemas are checked even on empty dictionaries, nested dictionaries keep their
native contents, and every native entry must belong to the current comparison
and match its before/after side:

```zirql
a = after | head(1);
{a: {a: a}} | count
```

This keeps the selected `after` operation as both keys and the inner value, so
`count` returns `1`; rendering happens only at an explicit output boundary.

[Fixed points](https://zayenz.se/zirql/guides/library-native/#fixpoint) must
preserve their side. The initial change stream must fit the item limit before
filtering. Flat pipelines and set chains do not consume a nesting level per
term.

Diff output follows a statement-end policy: `emit` passes the value through
without writing, while `json`, `markdown`, and `print` transform it. Each query
statement writes its final value once; bindings and `do` statements write
nothing. (By contrast, ordinary operation programs emit at each emitter stage.)
The CLI buffers all output until the complete program succeeds.

`markdown` on a change selection renders the native change table with its
context columns; strings, maps, and constructed data use Zirql's
[shared Markdown layouts](https://zayenz.se/zirql/guides/library-rendering/#render_report_markdown)
with diff's table framing, including header-only tables for empty string and
map results. Native before/after operation descriptors and change
classification come from Zirium.

Bindings preserve their stream side. The reserved bindings `before_document`
and `after_document` hold the two CLI labels for reports such as
`print("{before_document} -> {after_document}")`.

Supply required parameters with repeated `--param` options on inline programs
or `--program-file`:

```sh
zirium --param limit=2 --diff before.mlir after.mlir '
  param limit: int;
  fn label(n: int) -> string { "Selected: " ++ to_string(n) }
  let selected = after | head(limit + 0);
  let (title, total) = (label(selected | count), selected | count);
  {"title": title, "total": total} | json'
```

`head`, `tail`, and `check` accept computed count expressions (nonnegative
integers), and `check` also accepts an optional string message. Native
`users(index)` and `defs(index)` require literal indices.

Function signatures name native diff values with `Change`, `BeforeOperation`,
and `AfterOperation`; a before/after signature enforces that side even on an
empty selection. Native string selections are sequences, so pass an explicit
scalar projection such as `before_document | one` for a `string` argument.

Change JSON uses schema `zirium.diff.v1`, with endpoints carrying the operation
name, symbol context, structural path, and half-open byte range. `--jsonl` adds
both document labels and result-side attribution.

## Rust

```rust
use zirium::diff::{compare, ChangeField, DiffLimits, DiffOptions};
use zirium::query::{changed, changes};

let delta = compare(&before, &after, &registry,
    DiffOptions::default(), DiffLimits::default())?;
let after_ops = delta.query(
    &changes().filter(changed(ChangeField::Attributes)).after()
)?;
```

`Diff` borrows both immutable documents. Its handles are scoped to that
comparison and side, including empty projected selections. Surviving handles
stay native across bindings, while strings and counts evaluate to ordinary
values.

`DiffProgram::parse(source)` exposes the same textual program as a library API.
`evaluate` takes a comparison, both document labels, `EvaluationLimits`,
`EvaluationOptions`, and an emission callback receiving native
`DiffProgramOutput` values. `evaluate_with_budget` takes a caller-owned
`zirql::Budget` (including `Budget::for_program`), charging binding copies,
projections, nested traversal, and report construction against that single
allowance. The CLI uses its work and per-stream limits and rejects
`--max-results` in diff mode. JSON conversion and MLIR printing are explicit
rendering boundaries.

`parameters()` returns the required parameter declarations.
`evaluate_with_parameters` accepts typed `(String, zirql::ConstructedValue)`
pairs with default options and limits, and
`evaluate_with_parameters_and_budget` accepts `zirql::ParameterInputs`
(`ParameterInputs::Cli` for `name=value` strings) with a caller-owned budget.
The parameter-free methods reject missing declarations under the same admission
rules, and arguments are checked before preparation or callbacks run.

## Python

```python
import zirium
from zirium.query import changed, changes

delta = zirium.diff(before, after)
records = delta.query(changes().filter(changed("attributes")))
after_operations = delta.query(changes().after())
```

Python takes immutable snapshots of both documents, so snapshot-backed
operation wrappers stay valid if an original document is edited or dropped, at
the cost of keeping semantic storage for both inputs.

Use `change_input()` and `diff_op_input()` for relative typed expressions such
as fixed-point bodies; they do not reset to the full comparison.

## Scaling checks

The deterministic test suite checks that comparison work scales linearly when a
unique-operation chain or opaque payload doubles, and that oversized ambiguous
groups switch to the bounded fallback. Wall time is intentionally not a CI
assertion. Run the release driver at several adjacent sizes for local timing:

```sh
cargo run --release -p zirium --example diff_benchmark -- 64 128 256 512 1024
```

Each row reports size, workload case, input bytes, changes, matches, comparison
work, fallback counters, and elapsed milliseconds. Lowering runs before the
timer starts.
