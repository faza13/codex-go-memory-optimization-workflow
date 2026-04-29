# Go Memory Optimization Playbook

Use this file when you need more detailed execution guidance.

## Baseline First

- Measure before touching code whenever possible.
- Prefer `go test -bench . -benchmem ./...` for microbenchmarks.
- Use compiler escape output to explain why values move to heap.
- Treat profiles and benchmark numbers as stronger evidence than intuition.

## Allocation Reduction

- Preallocate slices, maps, and builders when the final size is known or bounded.
- Grow once instead of repeatedly.
- Combine related allocations when the data shape makes that practical.
- Avoid creating temporary strings or byte slices that are immediately discarded.

## Escape Reduction

- Check closures, interfaces, `fmt.*`, `reflect`, and returned references first.
- Try explicit local copies when the compiler can then keep data on stack.
- Avoid passing hot-path values through interfaces unless needed.
- Remember that large values may still end up on heap even when their lifetime is local.

## Retention Reduction

- Watch for subslices or substrings that keep large backing storage alive.
- Copy out the needed region when long-lived retention would otherwise dominate memory.
- Reuse buffers carefully; a reused large buffer can also become accidental retention.

## Structs, Pointers, And Access

- Reorder fields to reduce padding.
- Do not default to pointer receivers or pointer fields only for performance reasons.
- In tight loops, prefer access patterns that reduce pointer chasing and repeated dereferences.
- Small values are often cheap to copy and friendlier to caches.

## String And Byte Work

- Favor one deliberate concatenation strategy.
- Grow `strings.Builder` once when feasible.
- Avoid repeated `string` <-> `[]byte` churn in inner loops.
- Treat map lookups and comparisons as cases where some conversions may be optimized better than general-purpose temporary values.

## Pools And Reuse

- Use reuse only on proven hot paths with frequent same-shaped allocations.
- Keep pool ownership and lifecycle easy to reason about.
- Avoid pools that silently grow without bounds or retain oversized objects.

## Verification

- Re-run the exact same benchmark or workload.
- Compare `allocs/op`, `B/op`, peak heap, and GC behavior, not just elapsed time.
- Report if a change helped memory but hurt readability or CPU, or vice versa.
