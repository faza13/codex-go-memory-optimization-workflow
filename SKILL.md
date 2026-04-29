---
name: go-memory-optimization-workflow
description: Run a structured workflow to optimize Go code for lower memory use, fewer allocations, and less GC pressure. Use when Codex needs to improve a Go hot path, investigate memory-heavy benchmark or profile results, apply targeted fixes, and verify whether a change actually helped.
---

# Go Memory Optimization Workflow

## Overview

Optimize Go memory behavior without cargo-culting micro-optimizations. Use evidence first, make focused changes, and verify impact before claiming success.

## Workflow

1. Define the target.
   - Identify the function, loop, request path, or benchmark the user wants improved.
   - Prefer a measurable target such as `allocs/op`, `B/op`, heap growth, or GC frequency.
2. Gather evidence.
   - Read benchmark output, escape reports, profiles, or the hot code itself.
   - If no measurement exists, establish a baseline before changing behavior.
3. Classify the memory cost.
   - repeated allocations
   - heap escapes
   - retained backing memory
   - padding or pointer-chasing
   - short-lived garbage causing GC churn
4. Choose the least risky fix that addresses the mechanism.
   - preallocate
   - avoid temporary conversions
   - reduce boxing into interfaces
   - keep values on stack where practical
   - shorten object lifetimes
   - reorder fields or reshape data
   - reuse values only when it is safe and worth it
5. Implement narrowly.
   - Keep API changes minimal unless the baseline shows a real problem.
   - Preserve correctness and readability where possible.
6. Verify.
   - Re-run the same measurement.
   - Compare before and after.
   - Report wins, regressions, and uncertainty honestly.

## Tactics To Prefer

- Reserve exact capacity when you can estimate final size.
- Reduce temporary `string` and `[]byte` conversions.
- Use explicit local copies when they help the compiler avoid escapes.
- Avoid closures, interface-heavy helpers, or `fmt.*` in hot paths when they introduce avoidable allocations.
- Shrink retention windows by copying out the needed bytes instead of holding large backing arrays.
- Consider pools only for repeated same-shaped objects on proven hot paths.

## Tactics To Avoid Overusing

- Do not rewrite code into obscure forms without measurement.
- Do not introduce pooling when allocation volume is low or object reuse is hard to reason about.
- Do not assume pointers are cheaper than value copies for small structs.
- Do not claim a memory optimization is correct if verification only shows CPU changes.

## Useful Checks

- `go test -bench . -benchmem ./...`
- `go test -gcflags=-m ./...`
- Existing pprof or heap profile output if the user provides it
- Focused code inspection around `append`, builders, interfaces, closures, and returned slices or strings

## Reference Use

Read [references/optimization-playbook.md](references/optimization-playbook.md) for a deeper playbook based on the PDF's sections about allocations, escape analysis, GC pressure, structs, slices, strings, and interfaces.

## Example Triggers

- "Use $go-memory-optimization-workflow to reduce allocations in this parser."
- "Use $go-memory-optimization-workflow on this benchmark regression and verify whether the fix reduces `B/op`."
- "Use $go-memory-optimization-workflow to optimize this request path for lower GC pressure."
