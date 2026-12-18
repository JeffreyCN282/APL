# ASC diagnostics

[ASC overview](../../README.md#asc-compiler) · [Maximal munch](../language/lexical-structure.md#maximal-munch) · [Static conditional compilation](../language/compile-time-evaluation.md#static-conditional-compilation)

**Design outlook.** ASC should tell a programmer what failed, show the smallest useful source range and offer a concrete repair when the evidence supports one. The command line, IDE and AI agents should share a diagnostic record for the same source revision and build configuration. The codes, fields and examples below are proposals.

## One error, two views

Consider a file whose first line is `let x: Value<i32>=b`. The scanner correctly produces a single `>=` token. In this type annotation the parser expects a closing `>`. It has enough context to suggest a repair without changing the token stream.

```text
error[E1024]: expected '>' to close generic arguments, found '>='
 --> example.al:1:17
  |
1 | let x: Value<i32>=b
  |                 ^^
  |
help: separate the closing '>' from '='
  | let x: Value<i32> = b
```

A tool can consume the same finding without parsing the message.

```json
{
  "code": "E1024",
  "severity": "error",
  "stage": "parser",
  "message": "expected '>' to close generic arguments, found '>='",
  "source": { "file": "example.al", "revision": 42 },
  "span": { "startByte": 16, "endByte": 18 },
  "expected": [">"],
  "actual": ">=",
  "fixes": [
    {
      "title": "Separate the closing '>' from '='",
      "confidence": "high",
      "edits": [
        {
          "startByte": 16,
          "endByte": 18,
          "original": ">=",
          "replacement": "> = "
        }
      ]
    }
  ]
}
```

Ranges use zero-based UTF-8 byte offsets with an exclusive end in the [validated source snapshot](source-encoding.md#a-diagnostic-across-encodings). The terminal prints one-based lines and columns. An IDE adapter converts offsets against the same snapshot into its client's position encoding. The code identifies the diagnostic across translations. A client should use structured fields for logic and reserve the message for display.

### Repair and revalidation

1. Check that the source revision and original bytes still match. If either changed, request a fresh diagnostic.
2. Preview the edit. The parser can recover for further diagnostics while keeping the original source intact.
3. Apply the chosen edit and scan the changed region again. The corrected declaration now has separate `>` and `=` tokens.
4. Reparse and recheck affected declarations. The syntax error should disappear. A missing declaration of `Value` or `b` may still need attention.

For `let x: Value<Value<i32>>=b`, only the final `>=` needs repair. For `if (a>=b) { }`, the comparison is already valid. A global replacement would damage valid code. When the intended meaning is unclear, ASC should explain the alternatives and omit an automatic edit.

## Explaining static conditions

```text
@comptime if (ready()) {
    submit_device(packet)
}
```

Assume `ready()` reads a device register and returns `bool`. The type is correct. The value becomes available only at runtime.

```text
error: this static condition requires a compile-time value
  |
1 | @comptime if (ready()) {
  |               ^^^^^^^
note: ready() reads a device register at runtime
help: use an ordinary 'if' for a runtime decision, or use a
      build-time Boolean to select a device implementation
```

ASC should preserve the dependency trace from the required expression to the first runtime input. A related source range can point to the register read. Removing `@comptime` changes the program's obligations, so the two suggestions require a design choice.

A syntax error inside an inactive branch still belongs in the build diagnostics. An unresolved name there does not. An IDE may check another configuration separately and label its findings with the configuration that activated the code.

## Analysis roadmap

| Producer | Example finding | Useful evidence |
| --- | --- | --- |
| Scanner | Unterminated block comment | Opening delimiter and unmatched nesting depth |
| Parser | Missing generic closer | Expected token, actual token and a candidate edit |
| Semantic analysis | Integer used as a condition | Actual type and the scalar `bool` requirement |
| Compile-time evaluation | Runtime dependency in a required test | Evaluation trace and relevant source ranges |
| Static analysis | Possible out-of-bounds access | A feasible path, index range and array extent |
| Performance analysis | Possible divergence within a subgroup | Branch, lane-dependent input and target assumptions |
| Target validation | Workgroup exceeds a device limit | Requested size, target profile and supported limit |

Start with shared spans, diagnostic codes and parser recovery. Add semantic traces and revision-aware IDE fixes next. Later analyses can reuse the same format for related locations, symbols and target data. Distinguish required errors from advisory findings. A performance estimate should state its assumptions and remain separate from measured results.

Open decisions include code stability across releases, suppression of cascading errors, the wire format and how clients negotiate supported edits.
