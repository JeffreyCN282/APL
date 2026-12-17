# Compile-time evaluation

[APL overview](../../README.md) · [Definitions](definitions.md) · [Operators](operators.md) · [Type system](type-system.md)

**Design direction.** A [definition](definitions.md) requires a value at its declaration. The `@comptime` attribute describes a function's ability to participate in that evaluation. A compiler optimization can also precompute ordinary expressions when doing so preserves observable behavior.

## One function, two contexts

```text
@comptime
fn group_count(size: u32, group_size: u32) -> u32
contract {
    requires group_size > 0u32
}
algorithm {
    let q = size / group_size
    let r = size % group_size
    return q + u32(r != 0u32)
}

define GROUP_X = group_count(3840u32, 16u32)
define GROUP_Y = group_count(2160u32, 16u32)
let dynamic_x = group_count(read_width(), 16u32)
```

The definitions evaluate to 240 and 135. The local `q` and `r` live inside the evaluator's invocation and obtain their values from its arguments. Neither declaration asks an ordinary runtime binding to satisfy a `define` initializer.

The example assumes unsigned quotient and remainder, an explicit [Boolean conversion](type-system.md#boolean-type) that maps false to zero and true to one, and a runtime `read_width()` that returns `u32`. These spellings and the conversion policy are provisional.

**Proposal for review.** Allow a function marked `@comptime` to run in either context. Under this policy `dynamic_x` is legal. A stricter policy would reject this call. The function attribute alone does not settle which policy AL will adopt.

| Call site | Expected outcome under the dual-use proposal |
| --- | --- |
| `define X = group_count(17u32, 16u32)` | Must evaluate to 2 |
| `let x = group_count(17u32, 16u32)` | May fold to 2 or execute at runtime |
| `let x = group_count(read_width(), 16u32)` | Runtime call is legal |
| `define X = group_count(read_width(), 16u32)` | Error at the runtime input |
| `define X = group_count(17u32, 0u32)` | Error at the failed precondition, before division |

## Why the formula matters

The usual ceiling-division shortcut `(size + group_size - 1) / group_size` can overflow before division. With 32-bit wrapping arithmetic, a size of 4,294,967,295 and a group size of 16 would produce zero. Dividing first and adding one only for a nonzero remainder gives 268,435,456.

| Size | Group size | Expected groups |
| ---: | ---: | ---: |
| 0 | 16 | 0 |
| 1 | 16 | 1 |
| 16 | 16 | 1 |
| 17 | 16 | 2 |
| 3840 | 16 | 240 |
| 2160 | 16 | 135 |
| 4294967295 | 16 | 268435456 |
| 4294967295 | 1 | 4294967295 |

For positive group sizes, the correction cannot overflow. If the quotient is already the largest possible unsigned value, the divisor was one and the remainder is zero.

## Evaluation contract

The evaluator must use AL's operand widths, signedness, overflow policies, and shift semantics. A successful required evaluation and a runtime execution of the same defined operation on the same inputs must agree for the same target configuration. The optimization mode cannot change this result.

```text
define WRAPPED = 255u8 + 1u8                  # 0u8
define CAPPED  = add.saturate(255u8, 1u8)     # 255u8
define SHIFTED = 1u32 </ 32u32                # 1u32
define CLAMPED = lshift.clamp(1u32, 32u32)    # 0u32
```

A cross-compiler must evaluate a target layout query using the target's layout. If that information is required and unavailable at a definition, ASC should identify the missing fact. The host's native type width cannot supply the answer by accident.

## Proposed implementation sequence

1. **Typed expressions.** Evaluate literals, prior definitions, and a small documented set of total integer operations. Keep the result type and source span. Reject unsupported required expressions with a diagnostic.
2. **Function calls.** Bind constant arguments, check preconditions, evaluate supported local expressions, and retain a call trace for failures. Exclude runtime I/O, mutable external state, and nondeterministic inputs.
3. **Tooling.** Expose results through ASIL. Cache entries can include the function revision, typed arguments, dependent definitions, and any relevant target properties. Discard stale entries when any dependency changes.
4. **Reference execution.** Consider sharing arithmetic implementations with an ASIL evaluator or AIR-H interpreter. Compare folded and runtime results across supported targets.

A first implementation can stop after step 1. The function example describes the behavior to test once step 2 is available.

## Failure modes and open questions

- Required evaluation failures must be reported even if the declaration goes unused. A missed optional optimization alone should leave a valid runtime program intact.
- Should `@comptime` allow both execution contexts? Is a separate compile-time-only attribute necessary?
- Which control-flow and recursion constructs should be allowed, and how should an evaluation budget be specified? A required evaluation that exceeds its budget needs a distinct diagnostic.
- Should the compiler validate every possible path of an attributed function or only the path taken by a particular call? Define the type-checking obligations separately.
