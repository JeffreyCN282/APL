# Bit operations and reductions

[APL overview](../../README.md#language-design-notes) · [Operators](operators.md) · [Boolean type](type-system.md#boolean-type) · [Control flow](control-flow.md)

**Design direction.** A bit reduction consumes the bits of one fixed-width integer and produces one `bool`. A named operation states which question the caller is asking. AL keeps the same answer across target architectures and optimization modes.

## Bit and mask tests

Let `x` have integer type `T` with positive value width `N`. For the examples, a mask has the same type as `x`. Bit zero is the least significant bit, independent of the order of bytes in memory.

| Operation | Question | Equivalent predicate |
| --- | --- | --- |
| `bit.test(x, i)` | Is bit `i` set? | For `0 <= i < N`, extract bit `i` and compare it with zero. |
| `bit.any(x, mask)` | Is any selected bit set? | `(x & mask) != 0` |
| `bit.all(x, mask)` | Is every selected bit set? | `(x & mask) == mask` |

The second argument to `test` is an **index**. The second argument to `any` or `all` is a **mask**. In particular, `bit.test(4u8, 2u32)` is true and `bit.any(4u8, 2u8)` is false.

A zero mask selects no bits. Thus `bit.any(x, 0)` is false and `bit.all(x, 0)` is true. The latter follows because there is no selected bit that is clear. An application that requires a nonempty mask must check that separately.

```text
define ERROR_MASK = 0x0Cu32
define READY_MASK = 0x03u32

if (let status = read_status(); bit.any(status, ERROR_MASK)) {
    report_error(status)
} else if (bit.all(status, READY_MASK)) {
    dispatch()
}
```

This reads the register once. Consider `status = 0x83u32`. Both selected ready bits are set even though the entire register is not all ones. Replacing the second test with `bit.reduce_and(status)` would change its meaning.

## Six scalar reductions

Let `ones` be the number of set bits among exactly the *N* bits of the input.

| Intrinsic | True precisely when | Hardware notation for two-state bits |
| --- | --- | --- |
| `bit.reduce_or(x)` | `ones > 0` | `\|x` |
| `bit.reduce_and(x)` | `ones == N` | `&x` |
| `bit.reduce_xor(x)` | `ones` is odd | `^x` |
| `bit.reduce_nor(x)` | `ones == 0` | `~\|x` |
| `bit.reduce_nand(x)` | `ones < N` | `~&x` |
| `bit.reduce_xnor(x)` | `ones` is even | `~^x` |

NOR, NAND, and XNOR negate the final OR, AND, and XOR result once. This matters when a backend combines partial results. For example, XNOR returns true for zero set bits. Repeatedly applying binary XNOR to pairs without accounting for the reduction width can yield the wrong parity.

### Reference vectors

All rows use an eight-bit input. The output columns are Boolean values.

| Input | Ones | OR | AND | XOR | NOR | NAND | XNOR |
| --- | ---: | --- | --- | --- | --- | --- | --- |
| `0x00` | 0 | false | false | false | true | true | true |
| `0x01` | 1 | true | false | true | false | true | false |
| `0x80` | 1 | true | false | true | false | true | false |
| `0xB4` | 4 | true | false | false | false | true | true |
| `0xFE` | 7 | true | false | true | false | true | false |
| `0xFF` | 8 | true | true | false | false | false | true |

### Width and signedness

```text
let bits = 0xFFu8
let narrow = bit.reduce_and(bits)           # true
let widened = bit.reduce_and(u32(bits))     # false

let negative = -2i8
let odd = bit.reduce_xor(negative)          # true, 0xFE has seven set bits
```

An eight-bit value in a 32-bit register is still eight bits wide. Ignore padding and register extension bits. An explicit widening conversion changes the operand type, so the second reduction examines 32 bits. For signed inputs use the fixed-width two's complement representation. Do not take the absolute value before counting bits.

## Reduction domains

A bit, a vector element, and a participating [SPMD invocation](spmd.md) are different units. Keep the domain explicit even when two operations have the same mathematical combiner.

| Example | Input domain | Result |
| --- | --- | --- |
| `bit.reduce_or(word)` | Bits in one integer | One `bool` |
| `vector.reduce_or(words)` | Integer elements in one vector | One integer of the element type |
| `any(mask)`, `all(mask)` | Boolean elements in one vector | One `bool` |
| `subgroup.reduce_or(word)` | One integer per participating lane | One combined integer per participating lane |
| `subgroup.any(flag)`, `subgroup.all(flag)` | One Boolean per participating lane | A Boolean vote returned to each participant |
| `workgroup.reduce_or(word)` | One integer per participating work-item | A combined integer for each participant under the group's execution rules |

The scalar bit operations are the focus of this draft. The other rows describe the intended separation of domains. Their concrete types, participation rules, synchronization requirements, and behavior in divergent control flow need a separate collective-operation specification.

For two vector elements `0x01u8` and `0x02u8`, a vector OR reduction gives `0x03u8`. Applying `bit.reduce_or` to that result gives `true`. Only the second result is a valid scalar condition.

## Lowering and optimization

ASC can preserve a scalar reduction as an operation with a kind, input width, and Boolean result. An implementation can use a zero test for OR, a width-correct all-ones comparison for AND, and the low bit of a population count for XOR. All three complements can negate a Boolean. The target need not provide dedicated instructions.

A GPU backend may also recognize this pair of expressions.

```text
bit.reduce_or(subgroup.reduce_or(local_flags))
subgroup.any(bit.reduce_or(local_flags))
```

Both ask whether there exists a participating lane with a set bit. A transformation must keep the same participants at the same dynamic collective instance, preserve observable effects and synchronization, and evaluate the input once per participant. If another use needs the combined integer, the vote alone cannot replace it. Whether a vote is faster depends on the target.

## Open questions

- Choose the index type and out-of-range policy for `bit.test`. The examples assume valid unsigned indices. Shift-count wrapping does not imply that indexing wraps.
- Decide whether masks must always match the signedness of their operands.
- Specify population-count naming and its result type independently from parity.
- Define the execution requirements for subgroup and workgroup operations before making cross-domain rewrites generally available.
