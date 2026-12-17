# Lexical structure

[APL overview](../../README.md) · [Identifiers](identifiers.md) · [Comments](comments.md) · [Operators](operators.md)

**Design draft.** The scanner should produce the same token stream for a file before and after the IDE loads its imports. It may track lexical state, such as whether it is inside a block comment. It should never need to ask whether a name denotes a type.

## Reading these notes

The language notes describe a language under design. **Design direction** records the behavior the examples aim to preserve. **Proposal** marks a choice that still needs review. **Open questions** identify cases for which the examples do not establish a rule. Code fragments are test inputs for a future front end.

## Design direction

Keep angle brackets available for generics and comparisons. Use separate spellings for shifts. Reserve the hash sign for comments and keep the dollar sign out of user identifiers. Parse a [definition](definitions.md) as a declaration with an expression, without rewriting the source text.

Consider a type followed by an assignment and a separate expression.

```text
let input: Buffer<Vector<u32>> = load()
let page = address /> 12u32
```

The nested type ends in two single `>` tokens. The expression has one `/>` token. Neither choice depends on whether `Vector` or `address` has already been declared.

## Proposal for the first scanner

Accept UTF-8 source. Use ASCII for the first identifier grammar. Keep byte ranges for tokens and comments so a diagnostic can point to the original input. Treat LF and CRLF as one line break each. Preserve line breaks until the parser has a rule for continuing expressions across lines.

| Family | Sample input | Scanner output or action |
| --- | --- | --- |
| Words | `define WIDTH` | Recognize the complete word before testing for a keyword |
| Literals | `16u32`, `0xFFu8` | Preserve the digits, radix, and suffix for type checking |
| Delimiters | `( ) [ ] { } , :` | Keep each delimiter separate |
| Generic or comparison | `<`, `>` | Leave the role of each angle bracket to the parser |
| Shift | `</`, `/>` | Form one shift token when adjacent |
| Header separator | `;` | Separate a [header binding](control-flow.md#header-syntax) from its test |
| Logical and bitwise | `!`, `!=`, `&&`, `&` | Recognize adjacent multi-character spellings before their prefixes |
| Attribute | `@comptime` | Emit `@` followed by the word `comptime` |
| Comments | `#`, `#$`, `$#` | Follow the [comment states](comments.md#scanning-rules) |
| Quoted text | `"#$"` | Delimiters inside the literal have no comment effect |

Within a lexical state, pick the longest recognized spelling. This table covers the examples. It leaves the full punctuation, literal, and keyword inventories open. In particular, the README uses words such as `algorithm` and `schedule` whose status as reserved or contextual keywords needs a grammar decision.

### Token boundary tests

In this table, spaces in the output column separate tokens. Comments are omitted from that column.

| Input | Significant tokens | Reason |
| --- | --- | --- |
| `defineX` | `defineX` | A keyword prefix does not split a word |
| `T<U<V>>` | `T < U < V > >` | There is no shift token spelled `>>` |
| `x</2u32` | `x </ 2u32` | Adjacent left shift |
| `x/>2u32` | `x /> 2u32` | Adjacent right shift |
| `a#$$#b` | `a b` | An empty comment separates two words |
| `a<#$$#/b` | `a < / b` | Removing a comment cannot manufacture a shift |
| `@comptime fn f()` | `@ comptime fn f ( )` | Attribute followed by a declaration |
| `0..<K` | `0 ..< K` | The range in the README needs two dots after the integer |

The scanner can succeed on a sequence the grammar later rejects. For example, the separated `<` and `/` above need not form a valid expression.

The scanner emits the same comma token for `f(x, y)`, `(x, y)`, and `let (x, y) = pair`. The parser determines whether the enclosing construct is an argument list, a [tuple expression or a binding pattern](expressions.md#grouping-and-construction). No production gives comma a sequencing role.

## Open questions for the parser

- **Generic calls.** Both readings of `a<b>(c)` begin with the same tokens. Decide whether to restrict comparison chains, give explicit type application a distinct spelling, or specify another syntactic rule.
- **Closing angle followed by assignment.** If `>=` is one token, `Vector<u32>=v` needs a rule. The drafts write `Vector<u32> = v` with a space. No mandatory spacing rule has been adopted.
- **Line boundaries.** Decide whether a line break inside a block comment can end a statement. Keeping the original line breaks allows this decision to stay in the parser.
- **Literals.** Specify escapes, digit separators, valid suffixes, and the boundary between a number, a member access, and a range.
