# remap.py

Remaps the flat output of an Islandora Workbench `export_csv` or
`get_data_from_view` run to new paths on disk, computed from a
template of your choosing and the export's own manifest CSV. The
result can be a hierarchy, flat, or anything in between — that's
entirely up to the templates you give it.

Standalone — does not modify `islandora_workbench` itself, and never
moves or deletes anything from your original export. It only copies.

## Table of contents

- [Why this exists](#why-this-exists)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [How it works](#how-it-works)
- [Command-line options](#command-line-options)
- [Templating, in depth](#templating-in-depth)
  - [Tokens](#tokens)
  - [Folder template vs. filename template](#folder-template-vs-filename-template)
  - [Formatter syntax](#formatter-syntax)
  - [Formatter reference](#formatter-reference)
  - [Chaining formatters](#chaining-formatters)
  - [Blank values](#blank-values)
- [Multiple parents](#multiple-parents)
- [Collisions](#collisions)
- [Logging and the updated manifest](#logging-and-the-updated-manifest)
- [Known limitations](#known-limitations)
- [Examples](#examples)

## Why this exists

Workbench's `export_csv` and `get_data_from_view` tasks write every
downloaded file into a single flat directory — the manifest CSV is
really the only thing that tells you which file belongs to which
node, and where it sits in the collection's hierarchy. That's fine
for Workbench's own purposes, but not usually how you want files
organized afterward: by collection, by content type, by whatever
actually makes sense for browsing or archiving.

This script reads that manifest CSV and computes a new path for every
file from it — nested by parentage if that's what you ask for, flat if
it's not, named however you want using the CSV's own column values as
the building blocks.

## Requirements

- Python 3
- `ruamel.yaml` — **optional**, only needed if you use `--config`. The
  script works fine without it if you use `--file-columns` instead.

## Quick start

```bash
python3 remap.py \
    --csv export.csv \
    --folder-template "{field_model}/{title}" \
    --filename-template "{node_id}-{title}.{extension}" \
    --output-dir ./organized \
    --dry-run
```

Drop `--dry-run` once the planned output looks right.

## How it works

1. Reads the manifest CSV (automatically skipping `export_csv`'s own
   `REMOVE THIS COLUMN` / `LABEL` / `NUMBER OF VALUES ALLOWED` template
   rows, if present).
2. Figures out which column(s) actually hold file paths — via
   `--file-columns`, `--config`, or auto-detection, in that priority
   order (see [Command-line options](#command-line-options)).
3. For every node, builds its full folder path by walking up its
   parent chain (`field_member_of` by default) and rendering
   `--folder-template` once per ancestor level.
4. For every file in every file column, renders `--filename-template`
   and copies the file into place.
5. Prints a summary, and optionally writes a detailed log
   (`--log-file`) and/or an updated copy of the manifest reflecting the
   new paths (`--updated-manifest-csv`).

Nothing here is destructive. A file that's listed but missing on disk,
or a malformed row, gets a warning and a skip — not a crash.

## Command-line options

| Option | Required | Default | Purpose |
|---|---|---|---|
| `--csv` | Yes | — | The manifest CSV to read. |
| `--output-dir` | Yes | — | Root directory for the reorganized output. |
| `--folder-template` | No | `{node_id}` | Template for each node's own folder, applied once per ancestor level. |
| `--filename-template` | No | `{node_id}-{filename}.{extension}` | Template for the final filename. |
| `--config` | No | — | Path to the original Workbench YAML config. Used to reliably determine file columns, and to resolve `{file_type}` for the default `file` column via an optional `export_file_media_use_term_label` key (not a real Workbench setting — just an extra key this script looks for). |
| `--file-columns` | No | — | Comma-separated list of file-holding column names. Takes priority over `--config` and auto-detection. |
| `--parent-field` | No | `field_member_of` | CSV column holding each node's parent ID(s). |
| `--subdelimiter` | No | `\|` | Delimiter for multi-valued CSV fields, matching Workbench's own convention. |
| `--blank-placeholder` | No | *(empty)* | What a genuinely blank CSV column renders as. Letters, digits, underscore, hyphen only — anything else is rejected. See [Blank values](#blank-values). |
| `--multi-parent-mode` | No | `duplicate` | `warn` places a multi-parent node's file under its first parent only. `duplicate` copies it under every parent. |
| `--dry-run` | No | off | Print every planned action; touch nothing on disk. |
| `--log-file` | No | — | Path to write a detailed, durable log of every action. |
| `--updated-manifest-csv` | No | — | Path to write a copy of `--csv` with file columns rewritten to the new paths. Not written in `--dry-run` mode. |

## Templating, in depth

### Tokens

A token is anything in `{curly braces}` inside `--folder-template` or
`--filename-template`. There are three kinds:

**1. Real CSV columns** — any column name from your manifest, exactly
as it appears in the header: `{title}`, `{field_weight}`,
`{field_model}`, and so on.

**2. Derived tokens** — not real columns, computed by the script:

| Token | Meaning |
|---|---|
| `{node_id}` | The current node's ID. Always available. |
| `{file_type}` | The name of the file column the current file came from (e.g. `file`, `thumbnail_file`), or the `export_file_media_use_term_label` value from `--config` if set for the default `file` column. Only meaningful for the node whose file is actually being placed — renders empty for ancestor folder segments, since an ancestor isn't itself "a file." |
| `{filename}` | The original filename, without its extension. |
| `{extension}` | The original file's extension, without the dot. |

**3. Run-level tokens** — computed once, at the start of the run, and
identical across every file processed:

| Token | Format | Example |
|---|---|---|
| `{timestamp}` | `YYYYMMDD_HHMMSS` | `20261124_195017` |
| `{date}` | `YYYY-MM-DD` | `2026-11-24` |
| `{time}` | `HH-MM-SS` | `19-50-17` |
| `{username}` | OS username | `jsmith` |
| `{epoch}` | Whole seconds since 1970-01-01 | `1795549988` |

### Folder template vs. filename template

`--folder-template` is rendered **once per ancestor level**, not once
per file. If node `1143` (a collection) has member `28432`, and your
folder template is `{node_id}`, the resulting path is:

```
output_dir/1143/28432/
```

— each node's own template rendering nested inside its parent's.
`--filename-template` is rendered once per **file**, and always sits
at the end of that path.

Want everything flat, with no subfolders at all? Set
`--folder-template ""` — an empty template renders to nothing at every
level, and the script collapses that cleanly with no broken paths.

### Formatter syntax

Any token can have one or more **formatters** appended after a colon:

```
{token:formatter}
{token:formatter1:formatter2:formatter3}
```

Formatters apply left to right. Each one transforms the value further
before the next one runs.

### Formatter reference

| Formatter | Syntax | Applies to | What it does |
|---|---|---|---|
| Pad | `:pN` | Numeric values only | Zero-pads to `N` characters. See [below](#pad-p) for negative/non-numeric handling. |
| Char slice | `:cN-` | Any | Keep from character `N` to the end (1-indexed). |
| | `:cN-M` | Any | Keep characters `N` through `M` (1-indexed, inclusive). |
| | `:c-N` | Any | Keep the **last** `N` characters. |
| | `:c~N` | Any | Truncate to at most `N` characters **without splitting a word**. |
| Regex substitution | `:r/pattern/replacement/` | Any | `re.sub(pattern, replacement, value)`. |
| Literal substitution | `:s/old/new/` | Any | Plain find-and-replace — no regex, no escaping needed. |
| Uppercase | `:u` | Any | `"hello"` → `"HELLO"` |
| Lowercase | `:l` | Any | `"HELLO"` → `"hello"` |
| Title case | `:t` | Any | `"hello world"` → `"Hello World"` |
| ASCII-fold | `:a` | Any | Approximate accented characters to plain ASCII: `"café"` → `"cafe"`. See [limitations](#known-limitations). |
| Per-token default | `:d'value'` | Any | If this specific token is blank, use `value` instead — overrides `--blank-placeholder` for this one token. |

#### Pad (`:p`)

```
{field_weight:p4}
```

| Input | Output |
|---|---|
| `3` | `0003` |
| `32` | `0032` |
| `137` | `0137` |

Only works on non-negative integers. A negative value or non-numeric
value logs a warning and is left **unchanged** for that row, rather
than producing a misleading result:

```
WARNING: Node 1162: {field_weight:p4} -- unexpected negative value '-5', skipping padding for this row.
WARNING: Node 1162: {field_weight:p4} applied to non-numeric value 'abc', skipping padding for this row.
```

#### Char slice (`:c`)

The three fixed-position forms, on `"A Really Long Title-With-Suffix"`:

| Formatter | Result |
|---|---|
| `{title:c9-}` | `" Long Title-With-Suffix"` |
| `{title:c1-8}` | `"A Really"` |
| `{title:c-9}` | `"th-Suffix"` |

`:c~N` works differently from the other three — it's a **soft**
limit. If character `N` would land in the middle of a word, it backs
up to the nearest earlier space and cuts there instead, dropping the
partial word. If there's no space to back up to at all (one very long
word), it falls back to a hard cut at `N`. On
`"Aerial View of Pittsburgh"`:

```
{title:c~12}  -> "Aerial View"   (would have cut mid-word otherwise)
{title:c~5}   -> "Aeria"          (no space before position 5, hard cut)
```

Out-of-range slices never raise an error — they just return whatever
Python's own slicing produces (shorter, or the whole string).

#### Regex substitution (`:r`)

```
{title:r/[^a-zA-Z0-9]/_/}
```

`"Hello, World!"` → `"Hello__World_"`. Uses `sed`-style `/`-delimited
syntax: `r/pattern/replacement/`. An invalid pattern logs a warning and
leaves the value unchanged, rather than crashing the run.

#### Literal substitution (`:s`)

```
{title:s/Pittsburgh/Pgh/}
```

`"Aerial View of Pittsburgh"` → `"Aerial View of Pgh"`. Same
`/`-delimited shape as `:r`, but a plain string replacement — no
regex special characters to escape. Replaces every occurrence, not
just the first.

#### Case formatters (`:u`, `:l`, `:t`)

```
{title:u}   "aerial view"  -> "AERIAL VIEW"
{title:l}   "AERIAL VIEW"  -> "aerial view"
{title:t}   "aerial view"  -> "Aerial View"
```

#### ASCII-fold (`:a`)

```
{title:a}   "Café, naïve, Müller"  -> "Cafe, naive, Muller"
```

Uses Python's standard-library `unicodedata` (NFKD decomposition) —
no external transliteration package required. See
[limitations](#known-limitations) for what it doesn't handle.

#### Per-token default (`:d`)

```
{field_weight:d'none'}
```

If `field_weight` is blank for a given row, this renders `none`
instead — regardless of what `--blank-placeholder` is set to
globally. Unlike the global placeholder, a per-token default is
treated as a real, intended value: it won't trigger the
double-separator cleanup described in [Blank values](#blank-values)
below, since there's nothing "missing" about it.

A default can still be chained with other formatters afterward:

```
{field_weight:d'none':u}   -> "NONE" when blank
```

### Chaining formatters

Formatters apply in the order written:

```
{title:c1-8:u}
```

Slices to the first 8 characters, *then* uppercases the result. Order
matters — `{title:u:c1-8}` would uppercase first, then slice (same
end result here, but not always, depending on the formatters
involved).

### Blank values

When a real CSV column is genuinely blank, `--blank-placeholder`
controls what shows up in its place:

```bash
--blank-placeholder ""         # empty (the default)
--blank-placeholder "null"
--blank-placeholder "unknown"
--blank-placeholder 0
```

Restricted to letters, digits, underscore, and hyphen — anything else
is rejected outright with an error naming the specific disallowed
character(s), rather than silently rewriting what you typed.

**The empty default can produce a double separator.** If
`field_weight` is blank and your template is
`{node_id}-{field_weight}-{file_type}`, you'd get `1143--file`
(two hyphens) with naive substitution. This script cleans that up
automatically — collapsing to `1143-file` — but **only** for a hyphen
that was genuinely left dangling by an empty value, never a hyphen
that's part of real data (a negative `field_weight` like `-5` is left
completely untouched).

Derived tokens (`{node_id}`, `{file_type}`, `{filename}`,
`{extension}`) and run-level tokens never use `--blank-placeholder` at
all — they're either always present, or (for `{file_type}` on an
ancestor) simply don't apply at that point in the template, and render
as empty either way.

## Multiple parents

A node with more than one value in `field_member_of` is handled per
`--multi-parent-mode`:

- **`duplicate`** (default): places the file normally under the first
  parent, then copies it again under every additional parent.
- **`warn`**: places the file only under the first parent, and logs a
  warning naming every parent it was skipped for.

Copies, not symlinks — this keeps behavior identical across every
platform.

## Collisions

If two files would render to the exact same destination path — same
node, same template, same everything — the second one gets a numeric
suffix: `file.jpg`, `file_1.jpg`, `file_2.jpg`, and so on. This is
tracked correctly even during `--dry-run`, when nothing is actually on
disk yet to check against.

## Logging and the updated manifest

- **`--log-file`** writes every placement, duplication, skip, and
  failure to a file, with timestamps — a durable record the console
  alone doesn't keep.
- **`--updated-manifest-csv`** writes a fresh copy of your input CSV
  with file columns rewritten to the new destination paths, so the
  manifest stays accurate after reorganizing. Not written during
  `--dry-run`, since the paths wouldn't correspond to anything real
  yet.
- A file that exists but fails to actually copy (permissions, disk
  full, etc.) is logged as an error and skipped — one bad file never
  aborts the whole run.
- A file listed in the CSV that doesn't exist on disk is logged as a
  warning, naming the specific node and path, and skipped.
- A value starting with `http://` or `https://` is recognized as a URL
  and skipped (not a local file to relocate) — but unlike a missing
  file, URLs are currently only counted in the final summary, not
  logged individually per node.

## Known limitations

- **ASCII-fold (`:a`)** only handles characters with a clean Unicode
  decomposition (accented Latin letters). It won't convert non-Latin
  scripts or ligatures like `æ` to ASCII.
- **Pad (`:p`)** only supports non-negative integers by design —
  negative or non-numeric values are left unchanged with a warning,
  never silently mangled.
- **Regex (`:r`) patterns and literal substitutions (`:s`)** can't
  themselves contain a literal `}` character — the template-token
  parser treats `}` as the end of the token.
- This script never writes outside `--output-dir`, and never modifies
  or deletes anything in your original flat export.

## Examples

Flat, no subfolders, differentiated purely by filename:

```bash
python3 remap.py --csv export.csv \
    --folder-template "" \
    --filename-template "{node_id}-{field_weight:d'0'}-{file_type}.{extension}" \
    --output-dir ./organized
```

Nested by content type and title, title-cased and ASCII-folded for a
clean, portable folder name:

```bash
python3 remap.py --csv export.csv \
    --folder-template "{field_model}/{title:a:t:c~40}" \
    --filename-template "{node_id}.{extension}" \
    --output-dir ./organized
```

Reliable file-column detection via the original config, with a
durable log and an updated manifest:

```bash
python3 remap.py --csv export.csv \
    --config my_export.yml \
    --folder-template "{node_id}" \
    --filename-template "{node_id}-{file_type}.{extension}" \
    --output-dir ./organized \
    --log-file reorganize.log \
    --updated-manifest-csv export_reorganized.csv
```

Sortable page filenames — zero-padded weight so filenames sort in the
same order as the actual page sequence, title truncated at a word
boundary so it stays readable:

```bash
python3 remap.py --csv export.csv \
    --folder-template "{node_id}" \
    --filename-template "{field_weight:p4}-{title:c~30}.{extension}" \
    --output-dir ./organized
```

`field_weight` of `3` and a long title → `0003-A_Really_Long_Scanned_Page.jpg`

Cleaning up a messy, punctuation-heavy title into a safe, consistent
slug — strip everything except letters/digits/spaces/hyphens, then
lowercase:

```bash
python3 remap.py --csv export.csv \
    --folder-template "{node_id}" \
    --filename-template "{title:r/[^\\w\\s-]//:l}.{extension}" \
    --output-dir ./organized
```

`"Smith, John (ed.): Pittsburgh's History!"` → `smith_john_ed_pittsburghs_history.jpg`

An audit-trail-style structure using run-level tokens — useful when
multiple people or multiple runs might target the same output
location, so each run's files are clearly attributable:

```bash
python3 remap.py --csv export.csv \
    --folder-template "{username}/{date}/{field_model}" \
    --filename-template "{node_id}.{extension}" \
    --output-dir ./organized
```

A multi-parent collection where you'd rather just know about shared
items than duplicate them — logs which nodes have more than one
parent instead of copying a file to every one:

```bash
python3 remap.py --csv export.csv \
    --folder-template "{node_id}" \
    --filename-template "{node_id}-{file_type}.{extension}" \
    --output-dir ./organized \
    --multi-parent-mode warn \
    --log-file reorganize.log
```


