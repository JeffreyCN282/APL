# Characters, strings and Unicode

[Source encoding](../compiler/source-encoding.md) · [Type system](type-system.md) · [Lexical structure](lexical-structure.md) · [Constant evaluation](compile-time-evaluation.md)

**Design direction.** AL has one complete character type, two code unit types and two immutable string types. A character holds one Unicode scalar value. A string stores well-formed text in a specific encoding. An extended grapheme cluster can contain several scalars.

## Types and invariants

| AL type | Meaning | Representation |
| --- | --- | --- |
| `char` | One Unicode scalar, independent of encoding | 32-bit value |
| `char8` | One UTF-8 code unit | 8 bits |
| `char16` | One UTF-16 code unit | 16 bits |
| `str` | Immutable, well-formed UTF-8 | Variable number of `char8` units |
| `str16` | Immutable, well-formed UTF-16 | Variable number of `char16` units |

A scalar lies in U+0000–U+D7FF or U+E000–U+10FFFF. Neither a surrogate nor a value above U+10FFFF can inhabit `char`. The three character and code unit types are distinct from one another and from integers. Equal physical widths do not imply assignment, arithmetic, comparison or overload compatibility.

A single code unit need not be complete text. A buffer can contain a partial UTF-8 sequence or an unpaired UTF-16 surrogate while receiving data. Validate before publishing a string. Slicing text must preserve scalar boundaries. Cutting a grapheme is a separate concern for user-facing operations.

## Literals

```text
let latin: char = 'é'
let dragon: char = '🐉'
let same: char = '\u{1F409}'
let title: str = "Aé龍🐉"
let wide: str16 = u16"Aé龍🐉"
let embedded = "A\0B"              # Three scalars, including U+0000
```

Single quotes require exactly one scalar after escape processing. Ordinary double quotes produce UTF-8. An adjacent `u16` prefix selects UTF-16 regardless of the target OS. No implicit transcoding occurs at assignments, calls or comparisons.

| Input | Expected result |
| --- | --- |
| `'龍'` | One `char`, U+9F8D |
| `'e\u{0301}'` | Error. Two scalars even though they form one grapheme. |
| `'\u{D800}'`, `'\u{110000}'` | Error. Invalid scalar values. |
| `let n: u8 = 'A'` or `'A' + 1` | Error. No implicit integer interpretation. |
| `let s: str = u16"A"` | Error. Use explicit transcoding. |
| `u16 "A"` | Two tokens. The space prevents a literal prefix. |
| `u16value` | One identifier. |
| `u16"#$ text $#"` | One UTF-16 string literal containing comment punctuation. |

**Proposed spellings.** The examples use `\u{...}` for a scalar and `\0` for NUL. A possible extension would admit `u8'A'` as one `char8` and `u16'龍'` as one `char16`. It would reject `u8'é'` and `u16'🐉'` because each needs two units in its respective encoding. The prefix proposal creates no second full character type.

## Counts and indexing

Always specify the unit of measurement. AL omits an ambiguous string `length()` and bare integer indexing such as `s[2]`. Counts exclude metadata, capacity, a file BOM and any extra terminator used by a foreign interface. An embedded U+0000 counts as data.

| Text | Type | Bytes | Units | Scalars | Graphemes |
| --- | --- | ---: | ---: | ---: | ---: |
| `"Aé龍🐉"` | `str` | 10 | 10 | 4 | 4 |
| `u16"Aé龍🐉"` | `str16` | 10 | 5 | 4 | 4 |
| `"é"` | `str` | 2 | 2 | 1 | 1 |
| `"e\u{0301}"` | `str` | 3 | 3 | 2 | 1 |
| `u16"🐉"` | `str16` | 4 | 2 | 1 | 1 |
| `"A\0B"` | `str` | 3 | 3 | 3 | 3 |

| Count | Access or iteration | Logical element |
| --- | --- | --- |
| `s.byte_count()` | `s.bytes()[i]` | `u8` in documented storage order |
| `s.unit_count()` | `s.units()[i]` | `char8` or `char16` |
| `s.scalar_count()` | `s.scalar_at(i)`, `s.scalars()` | `char` |
| `s.grapheme_count()` | `s.grapheme_at(i)`, `s.graphemes()` | A text span in the original encoding |

For `title` above, zero-based unit index 2 denotes the second byte of é, `A9`. Scalar index 2 denotes 龍. For `wide`, unit index 2 is `9F8D`. The final dragon occupies UTF-8 units `F0 9F 90 89` or UTF-16 units `D83D DC09`.

A contiguous view can keep byte and unit counts in constant time. Scalar and grapheme access can require a linear scan without an index. Prefer iteration for a full traversal. The bounds error policy, concrete span types and UTF-16 byte view order remain open. Specify byte order explicitly when serializing UTF-16, for example with the proposed `to_bytes_le()` and `to_bytes_be()`.

## Equality and normalization

Equality on the same string type compares code unit sequences exactly. It performs no case folding or normalization. Choose a common encoding explicitly before comparing different string types.

```text
let a = "é"
let b = "e\u{0301}"
let exact = a == b                                          # false
let equivalent = unicode.normalize_nfc(a) == unicode.normalize_nfc(b)  # true
```

Use Unicode NFC when the application requests canonical composition. Additional proposed library operations include NFD, NFKC, NFKD and checks for each form. Normalizing two fragments separately does not guarantee that their concatenation is normalized. For example, appending a combining acute accent to `"e"` can create a composition across the join. Treat grapheme boundaries across joins with the same care.

## Construction and conversion

```text
var name = "Astra"
name = "Sol"                       # Rebind the variable.
name.units()[0] = u8'A'            # Error even if code unit literals are supported.

let message = {
    var builder = StringBuilder()
    builder.append("Hello, ")
    builder.append('🐉')
    builder.build()
}
```

Strings and literals remain immutable through all aliases. Use a builder for edits. The proposed UTF-16 counterpart is `StringBuilder16`. A successful build publishes valid immutable text. Later builder mutations must never modify an already published value. A consuming build can transfer unique storage if ownership permits. Exact builder lifetimes, views and storage layouts are open.

**Proposed library operations.** A checked scalar constructor must reject invalid input. Encoding a scalar may yield multiple units. Decoding arbitrary bytes or code units needs a failure path. Explicit conversion between valid strings preserves the scalar sequence.

```text
define DRAGON = '🐉'
define CODE = unicode.scalar(DRAGON)       # U+1F409 as u32
define SIZE8 = utf8.unit_count(DRAGON)     # 4
define SIZE16 = utf16.unit_count(DRAGON)   # 2
define NAME16 = utf16.encode("Astra")
let name8 = utf8.encode(NAME16)
```

These examples assume the operations are available to ASC's constant evaluator. The compiler and runtime must agree on the [Unicode data version](../compiler/source-encoding.md#reproducible-text-operations). Foreign string adapters must account for termination, embedded NUL, element width and lifetime. A foreign wide character type cannot be assumed to match `char16`.

## Unicode references

- [Unicode core specification, chapter 3](https://www.unicode.org/versions/Unicode17.0.0/core-spec/chapter-3/) covers scalar values and well-formed encoding forms.
- [UAX #15](https://www.unicode.org/reports/tr15/) defines normalization forms.
- [UAX #29](https://www.unicode.org/reports/tr29/) defines default extended grapheme boundaries.
