# Operators and arithmetic semantics

[APL overview](../../README.md) · [Type system](type-system.md) · [Lexical structure](lexical-structure.md) · [Compile-time evaluation](compile-time-evaluation.md)

**Design direction.** AL gives built-in operators fixed meanings and excludes user-defined operator overloading. Once the operand types are known, ASC can record the resolved operation without searching for a user-defined operator body. The examples below cover fixed-width integers.

## Operator mapping

| Source | Canonical operation | Status |
| --- | --- | --- |
| `a + b` | `add.wrap(a, b)` | Default integer addition |
| `a - b` | `sub.wrap(a, b)` | Proposed extension of the addition rule |
| `a * b` | `mul.wrap(a, b)` | Proposed extension of the addition rule |
| `a </ s` | `lshift.wrap(a, s)` | Working left-shift spelling |
| `a /> s` on an unsigned value | `lrshift.wrap(a, s)` | Proposed signedness rule |
| `a /> s` on a signed value | `arshift.wrap(a, s)` | Proposed signedness rule |

The shift spellings leave `>>` available as two adjacent closing angle brackets. The named operations express logical and arithmetic shifts directly. No third right-shift token is needed under this proposal.

## Integer addition

Let *N* be the value width of the operand type and *S* the mathematical sum before truncation. The range of the type determines overflow.

| Operation | Rule | Example for 250u8 and 10u8 |
| --- | --- | --- |
| `add.wrap` | Keep the low *N* bits of *S* and interpret them in the operand type | `4u8` |
| `add.saturate` | Clamp *S* to the representable range | `255u8` |
| `add.checked` | Signal whether the exact sum is representable | Overflow |
| `add.overflowing` | Proposed pair of wrapped value and overflow flag | `(4u8, true)` |

For signed eight-bit inputs 127 and 1, wrapping produces −128 and saturation produces 127. The result interface for `add.checked` is open. A candidate is `Result<T, Overflow>`. Under that candidate an overflow value can itself be a valid compile-time result. Failing to evaluate an expression is a different condition.

## Shift counts

**Working proposal.** Let `N = bitwidth(a)` with `N > 0`. The examples accept an unsigned count `s`. Use its entire value before applying either policy. In particular, do not truncate the count to a target shift-count register first.

- **Wrap** uses `k = s % N`. This wraps the count. Bits shifted out of the value are discarded.
- **Clamp** uses `k = min(s, N)`. The endpoint `k = N` is defined explicitly below.

| Operation family | For 0 ≤ k < N | At k = N |
| --- | --- | --- |
| `lshift` | Shift left and fill low bits with zero | Zero |
| `lrshift` | Shift right and fill high bits with zero | Zero |
| `arshift` | Shift right and replicate the original most significant bit | All zeros or all ones according to that bit |

Each family accepts `.wrap` or `.clamp`. At zero the input is unchanged. At the clamp endpoint, a backend may synthesize the answer directly. A backend shift instruction that rejects a count of *N* cannot implement the endpoint unaided.

### Boundary vectors

Input `a = 0x80000001u32`. Each output below is a 32-bit hexadecimal bit pattern.

| Count | Left wrap | Left clamp | Logical right wrap | Logical right clamp |
| ---: | --- | --- | --- | --- |
| 0 | `80000001` | `80000001` | `80000001` | `80000001` |
| 1 | `00000002` | `00000002` | `40000000` | `40000000` |
| 31 | `80000000` | `80000000` | `00000001` | `00000001` |
| 32 | `80000001` | `00000000` | `80000001` | `00000000` |
| 33 | `00000002` | `00000000` | `40000000` | `00000000` |
| 64 | `80000001` | `00000000` | `80000001` | `00000000` |
| 256 | `80000001` | `00000000` | `80000001` | `00000000` |

A second set exercises sign fill. Interpret `0xFE` as the signed value −2 in eight bits.

| Count | Arithmetic right wrap | Arithmetic right clamp |
| ---: | ---: | ---: |
| 0 | −2 | −2 |
| 1 | −1 | −1 |
| 7 | −1 | −1 |
| 8 | −2 | −1 |
| 9 | −1 | −1 |
| 256 | −2 | −1 |

### A practical edge case

The common low-bit mask formula needs care at full width. For a 32-bit all-ones mask, wrapping the count in `(1u32 </ 32u32) - 1u32` yields zero under the proposed subtraction rule. The following expression also works at the endpoint.

```text
define WIDTH = 32u32
define MASK = sub.wrap(lshift.clamp(1u32, WIDTH), 1u32)
# MASK = 0xFFFFFFFFu32
```

For widths greater than 32 this expression still yields all ones. A caller that needs a diagnostic for an excessive width must check the width separately.

## Lowering obligations

An AIR operation should retain value width, fill policy, and count policy until a pass has implemented them. For a 32-bit left shift, one possible lowering uses the following pseudocode.

```text
safe_count = s % 32
candidate  = shift_left_32(a, safe_count)
wrapped    = candidate
clamped    = select(s >= 32, 0u32, candidate)
```

This keeps the shift count in range even if both inputs to `select` are evaluated. A mask of `N - 1` can replace the remainder only for power-of-two widths. For example, at width 24 a count of 24 wraps to zero, while `24 & 23` gives 16.

## Open questions

The full table of precedences, associativity, compound assignments, signed shift counts, division by zero, and signed division overflow remains open. Explicit parentheses in these examples avoid depending on a future precedence decision.
