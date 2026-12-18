# Source encoding and toolchain text

[Language notes](../../README.md#language-design-notes) · [Scanner](../language/lexical-structure.md) · [Text values](../language/text.md) · [Diagnostics](diagnostics.md)

**Design direction.** UTF-8 is the common text encoding of the Astra toolchain. The lexer reads a validated UTF-8 snapshot. A file originally written in another encoding goes through a separate import step before lexing. A UTF-16 string literal in that file still describes a UTF-16 value at runtime.

## Encoding boundaries

| Boundary | Rule |
| --- | --- |
| AL files, IDE source buffers and toolchain text exchange | Use UTF-8. Save new source files without a byte order mark (BOM). |
| ASIL Text, AIR Text and diagnostic text | Use UTF-8 independently of the host locale and compilation target. |
| AIR Binary | The binary format defines its own fields. Embedded text must have an explicit encoding contract. |
| Source locations | Use half-open UTF-8 byte ranges in one identified snapshot. Convert to the editor's position units at its boundary. |
| Literal values | Select the value encoding from the [literal spelling](../language/text.md#literals), independently of the file encoding. |

The UTF-8 rule covers comments and quoted text. [Identifier grammar](../language/identifiers.md#proposed-initial-grammar) separately determines which characters can occur in names. The initial ASCII identifier proposal remains unchanged.

## Import before scanning

**Proposed deterministic import policy.** The IDE and batch compiler should agree when given identical bytes and import settings.

1. Inspect a leading signature and any explicit encoding declaration from the project or import command. Diagnose conflicts. Recognize the longest supported signature first. A single UTF-8 BOM at byte zero may be consumed as a file signature.
2. Decode an explicitly identified source strictly. For example, use a UTF-16 BOM to select byte order, or require a configured byte order for unmarked UTF-16. Require an explicit codec for legacy encodings such as GBK or Shift-JIS.
3. With no encoding information, require valid UTF-8. A byte sequence can be valid in multiple encodings. Report invalid input with a byte location and a way to select the intended codec. The IDE can suggest a likely import, but a guess cannot silently change a build.
4. Transcode the decoded text into the UTF-8 snapshot. Preserve line endings and scalar sequences. Do not normalize text, inject replacement characters or strip embedded U+FEFF. Treat LF and CRLF as one logical line break each.
5. Keep the original file intact until an explicit save or conversion. Associate the snapshot with its origin, original encoding and source map. Invalidate dependent results if the decoding settings change.

An actual U+FFFD in a valid source file is ordinary data. Inserting it as error recovery would change the program. Incremental editor recovery may show incomplete text but must flag it as unsuitable for a successful build.

## A diagnostic across encodings

Take a UTF-16LE file with a two-byte BOM whose first line reads as follows.

```text
let s = "🐉"
```

| Range of the dragon | Start | End, exclusive |
| --- | ---: | ---: |
| Original file bytes including the BOM | 20 | 24 |
| UTF-8 snapshot bytes without the BOM | 9 | 13 |
| Zero-based UTF-16 editor columns on line 0 | 9 | 11 |

The nine ASCII characters before the dragon occupy nine UTF-8 bytes or eighteen UTF-16 bytes. The dragon occupies four bytes in either encoding. Mapping either endpoint by a fixed scale factor would be wrong. A [quick fix](diagnostics.md#repair-and-revalidation) must use the matching revision and map both endpoints back to the editor. Reject an edit that cuts a scalar in half.

## Reproducible text operations

Record the Unicode data version and any segmentation profile used for compile-time text processing. The runtime must provide matching semantics for the same build. Include those dependencies in cached results for normalization or grapheme segmentation. The concrete version and configuration syntax remain open.

| Test input | Expected handling |
| --- | --- |
| UTF-8 with or without a leading BOM | Same token stream and snapshot offsets |
| UTF-16LE and UTF-16BE with signatures, same text | Same UTF-8 snapshot, distinct source maps |
| Unmarked bytes `C3 A9` | UTF-8 by default. An explicit legacy import may decode differently. |
| Unmarked bytes `C3 28` | Invalid UTF-8. Diagnose before scanning. |
| UTF-16LE with a trailing isolated high surrogate | Reject the incomplete sequence. |
| A composed and a decomposed spelling inside quotes | Retain both spellings for [explicit normalization](../language/text.md#equality-and-normalization). |
