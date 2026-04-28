---
name: splitby
description: Use this skill whenever the user wants to split text by a delimiter and select specific fields, bytes, or characters from the result, especially when invoking the `splitby` CLI tool. Trigger on requests involving field extraction from CSVs, logs, paths, or structured text; when the user mentions `splitby`, `cut`, `awk` for field selection, or asks to "get the Nth field/column", "split by X and take Y"; or when piping output that needs delimiter-based parsing. Prefer this over hand-rolled `cut`/`awk` snippets when `splitby` would be cleaner, especially for regex delimiters, multi-byte characters, or out-of-range handling.
---

# splitby

`splitby` is a high-performance CLI tool that splits text by a delimiter and selects parts of the result. It is a more powerful alternative to `cut`, with regex support and multi-threading.

## Usage format

```
splitby [options] <delimiter> <selections>
```

The delimiter can be a **literal string** (e.g. `,`) or a **regex** wrapped in `/…/` (e.g. `/\s+/`).

The delimiter can be passed as the first positional arg (implicit) or explicitly with `-d`/`--delimiter=`. **If you use implicit delimiter syntax, all flags must come before it** — anything after the delimiter is parsed as a selection, so `splitby "," --strict 1` would error. Use `-d ,` when mixing flags and implicit position doesn't work.

Selections are **1-based indexes**. Negative indexes count from the end (`-1` = last). Use `--` before selections to stop flag parsing if needed.

## Selections

| Syntax            | Meaning                      |
| ----------------- | ---------------------------- |
| `2`               | Field 2                      |
| `-1`              | Last field                   |
| `2-4`             | Fields 2 through 4           |
| `-3--1`           | Third-from-last through last |
| `2--1`            | Field 2 through last         |
| `first` / `start` | Field 1                      |
| `last` / `end`    | Last field                   |
| `first-last`      | All fields                   |

Multiple selections: pass as separate args (`1 3 5`) or comma-separated (`1,3,5`) or mixed (`1-2,4 6`). Selections are output in the order specified.

Omitting all selections outputs everything (the full record, delimiter preserved).

## Input modes

| Flag                       | Behaviour                                                 |
| -------------------------- | --------------------------------------------------------- |
| _(default)_                | **Per-line**: processes each line independently           |
| `-w` / `--whole-string`    | Treat entire input as one string                          |
| `-z` / `--zero-terminated` | Records separated by null bytes (for `find -print0` etc.) |

## Selection modes

| Flag                  | Behaviour                                              |
| --------------------- | ------------------------------------------------------ |
| _(default)_           | **Fields**: split by delimiter (requires delimiter)    |
| `-b` / `--bytes`      | Select individual bytes (no delimiter needed)          |
| `-c` / `--characters` | Select Unicode grapheme clusters (no delimiter needed) |

Chars mode respects visible characters (e.g. `café` has 4 chars). Bytes mode does not. Join is not supported in bytes mode.

## Core flags

| Flag                  | Short | Description                                        |
| --------------------- | ----- | -------------------------------------------------- |
| `--delimiter=<VALUE>` | `-d`  | Specify delimiter (required in fields mode)        |
| `--input=<FILE>`      | `-i`  | Read from file instead of stdin                    |
| `--output=<FILE>`     | `-o`  | Write to file instead of stdout                    |
| `--count`             |       | Print the number of fields instead of their values |
| `--invert`            |       | Select everything _except_ the given selection     |
| `--skip-empty`        | `-e`  | Ignore empty fields when indexing/counting         |
| `--no-skip-empty`     | `-E`  | Re-enable empty fields (last flag wins)            |

Note: `--per-line` has **no short form**. The `-p` flag is for `--placeholder`.

## Join

By default, splitby preserves the actual delimiters from the input between selected fields. Override with:

```
--join=<value>    or    -j <value>
```

Value can be a literal string, a hex sequence (`0x2C` = `,`), or a keyword:

| Keyword          | Behaviour                                             |
| ---------------- | ----------------------------------------------------- |
| `auto`           | After-previous → before-next → space (fallback chain) |
| `after-previous` | Delimiter that followed the previous selected field   |
| `before-next`    | Delimiter that precedes the next selected field       |
| `first`          | First delimiter found in the record                   |
| `last`           | Last delimiter found in the record                    |
| `space`          | Space character                                       |
| `none`           | No separator (concatenate)                            |

Join is not supported in bytes mode.

## Placeholder

When a selection is out of bounds, it is normally skipped. Use `--placeholder` to emit a value instead:

```
--placeholder=<value>    or    -p <value>
```

Accepts a string or hex sequence. With a placeholder, out-of-range indexes emit the placeholder rather than being silently dropped.

## Align

`--align` (or `--align=left/right/squash/none`) pads fields with spaces so columns line up across lines. Only works in **per-line + fields mode** (errors in whole-string, bytes, or chars mode). Uses display width (handles emoji, combining chars, ANSI codes correctly).

- `left` (default): pads each field on the right with spaces, before the delimiter — `a    ,bb`
- `right`: pads each field on the left with spaces, after the delimiter — `    a,    bb`
- `squash`: keeps the delimiter attached to the preceding text and pads before the next field — `a,    bb`. Useful when the delimiter is punctuation that should stay with its word (e.g. commas).
- `none`: no alignment

## Strictness

| Flag                   | Default | Effect                                                |
| ---------------------- | ------- | ----------------------------------------------------- |
| `--strict`             |         | Enable all strict options                             |
| `--no-strict`          |         | Disable all strict options                            |
| `--strict-bounds`      | off     | Error if index is out of range                        |
| `--strict-return`      | off     | Error if output would be empty                        |
| `--strict-range-order` | **on**  | Error if range start > end (e.g. `3-1`)               |
| `--strict-utf8`        | off     | Error on invalid UTF-8 (default: replace with U+FFFD) |

Disable flags exist for all: `--no-strict-bounds`, `--no-strict-range-order`, etc. Last flag wins.

## Examples

```sh
# Field selection
echo "apple,banana,cherry" | splitby , 2          # banana
echo "a:b:c:d" | splitby : 2-3                   # b:c
echo "a b c d" | splitby " " -1                  # d
echo "a b c d" | splitby " " first-last          # a b c d

# Regex delimiter
echo "foo  bar" | splitby "/\s+/" 1              # foo
echo "a,b;c" | splitby -d "/[,;]/" 1 3          # a,c

# Multiple selections
echo "a,b,c,d" | splitby , 1 3                  # a,c
echo "a,b,c,d" | splitby , 1,3                  # a,c  (same result)

# Per-line (default): runs once per line
printf "a,b\nc,d\n" | splitby , 2               # b\nd

# Whole-string: treats all input as one blob
printf "a,b\nc,d\n" | splitby -w , 2            # b

# Character mode (Unicode-aware)
echo "café" | splitby -c 1-4                    # café
echo "café" | splitby --count --characters      # 4

# Byte mode
echo "hello" | splitby -b 1-3                  # hel

# Count fields
echo "a,b,,c" | splitby --count -d ,           # 4
echo "a,b,,c" | splitby --count -e -d ,        # 3  (skip-empty)

# Invert
echo "a b c d" | splitby " " --invert 2        # a c d

# Custom join
echo "a,b,c" | splitby -d , --join="|" 1 2 3  # a|b|c
echo "a,b,c" | splitby -d , --join=none 1 3   # ac

# Placeholder for out-of-bounds
echo "a,b" | splitby -d , --placeholder=? 1 5 2   # a,?,b

# Align columns
printf "apple,banana\na,b\n" | splitby -d , --align 1 2
# apple,banana
# a    ,b

# Strict modes
echo "a b c" | splitby " " --strict-bounds 5  # error: index out of bounds
echo "a b c" | splitby " " 3-1                # error: strict-range-order (default on)
echo "a b c" | splitby " " --no-strict-range-order 3-1  # (no output)

# File I/O
splitby -i data.csv -o out.txt -d , 1 3

# Zero-terminated (for find -print0)
find . -name "*.txt" -print0 | splitby -z -d "/" --join="\n" last
```

## Important gotchas

- **`-p` is `--placeholder`**, not `--per-line`. `--per-line` has no short form.
- Regex delimiters must be wrapped in `/…/`; without slashes, the string is treated literally (so `/[,;]/` splits on `,` or `;`, but `[,;]` is a literal 3-char string).
- Index `0` is invalid and errors.
- Implicit delimiter ordering: flags must precede the implicit delimiter, or use `-d` explicitly.
- `--align` only works in per-line + fields mode.
- Join is not supported in bytes mode.
- Terminator (newline) is preserved from input: if input has a trailing newline, output does too; if not, neither does output (when piped/non-terminal).
