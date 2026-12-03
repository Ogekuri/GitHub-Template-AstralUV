# Files Structure
```
.
└── src
    ├── githubtemplateastraluv
    │   ├── __init__.py
    │   ├── __main__.py
    │   ├── colors.py
    │   ├── config_render.py
    │   ├── config.py
    │   ├── core.py
    │   ├── management.py
    │   └── version_check.py
    └── templateastraluv
        ├── __init__.py
        ├── __main__.py
        └── core.py
```

# __init__.py | Python | 18L | 0 symbols | 1 imports | 12 comments
> Path: `src/githubtemplateastraluv/__init__.py`

## Imports
```
from githubtemplateastraluv.core import main
```


---

# __main__.py | Python | 14L | 0 symbols | 2 imports | 8 comments
> Path: `src/githubtemplateastraluv/__main__.py`

## Imports
```
import sys
from githubtemplateastraluv.core import main
```


---

# colors.py | Python | 67L | 2 symbols | 2 imports | 27 comments
> Path: `src/githubtemplateastraluv/colors.py`

## Imports
```
import json
from typing import Any
```

## Definitions

- var `COLOR_CONFIG_JSON = (` (L23)
### fn `def notification_colors() -> dict[str, str]` (L53-67)
- @brief Ordered palette of color token to ANSI SGR prefix.
- @brief Resolve the hardcoded ANSI prefixes for notifications.
- @details Shared registry view of `COLOR_CONFIG["palette"]` consumed by
- @details Selects `PALETTE` entries through the `COLOR_CONFIG["notifications"]` assignment (REQ-041); hardcoded values need no I/O and cannot fail (REQ-026).
- @return {dict[str, str]} Mapping with `new_version_color` and `error_color` ANSI SGR prefix strings.
- @satisfies REQ-026 REQ-040 REQ-041

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`COLOR_CONFIG_JSON`|var|pub|23||
|`notification_colors`|fn|pub|53-67|def notification_colors() -> dict[str, str]|


---

# config.py | Python | 811L | 28 symbols | 7 imports | 69 comments
> Path: `src/githubtemplateastraluv/config.py`

## Imports
```
import json
import os
import sys
import tempfile
from dataclasses import dataclass
from pathlib import Path
from typing import Any
```

## Definitions

### class `class ParamSpec` `@dataclass(frozen=True)` (L38-64)
- @brief Immutable schema descriptor of one configuration parameter.
- @details `token` equals the CLI path token byte for byte (REQ-022); drives parsing, validation, defaults, display, and documentation (DES-010).
- fn `def constraints(self) -> str` (L57-64)
  - @brief Constraints fragment rendered after the type label.
  - @return {str} Constraint summary, e.g. `7 allowed values`.

### class `class SectionSpec` `@dataclass(frozen=True)` (L66-91)
- @brief Immutable schema descriptor of one fixed-schema section.
- @details Fixed-schema dictionary branch; whole-section `--set` replaces the branch with a schema-compatible JSON object and `--unset` restores all parameter defaults (REQ-018).
- fn `def param(self, token: str) -> ParamSpec | None` (L80-91)
  - @brief Ordered parameter descriptors of the section.
  - @brief Look up a parameter descriptor by canonical token.
  - @param token {str} Exact parameter path token (case-sensitive).
  - @return {ParamSpec | None} Matching descriptor; None if absent.

### fn `def section(token: str) -> SectionSpec | None` (L141-155)
- @brief Schema token to SectionSpec index for O(1) path resolution.
- @brief Look up one schema section descriptor by canonical token.
- @details Public schema access point (DES-058): cross-module consumers (renderers, documentation builders) resolve sections through this API instead of module-private indices; `token` equals the CLI path token byte for byte (REQ-022). Complexity: O(1) dictionary lookup.
- @param token {str} Exact section path token (case-sensitive).
- @return {SectionSpec | None} Matching descriptor; None if absent.
- @satisfies DES-010 DES-058

### class `class ConfigError(Exception)` : Exception (L156-164)
- @brief Configuration error carrying a user-facing diagnostic.
- @details Raised for invalid paths, values, JSON, validation failures, and unrecoverable filesystem conditions; handlers render the message on stderr and exit 1 (REQ-023).

### fn `def config_path() -> Path` (L165-179)
- @brief Resolve the absolute global configuration file path.
- @details Prefers the `HOME` environment variable (CTN-008 consistency with the version-check cache); falls back to `Path.home()` when unset. No project-local configuration layer exists.
- @return {Path} Absolute path of the global configuration JSON file.

### fn `def default_config() -> dict[str, dict[str, str]]` (L180-193)
- @brief Build the schema-default configuration payload.
- @return {dict[str, dict[str, str]]} Section token to parameter token to default value, in canonical schema order.
- @note The persisted file never stores this full form; persistence holds only non-default entries (REQ-049).

### fn `def prune_defaults(payload: dict[str, Any]) -> dict[str, dict[str, str]]` (L194-224)
- @brief Prune default-equal entries from a validated payload.
- @details Walks the schema in canonical order, keeping only parameters whose current value differs from the schema default (REQ-050) and dropping sections left without entries (REQ-051); the result is the canonical persistable form holding exclusively non-default entries (REQ-049). The input payload is never mutated.
- @param payload {dict[str, Any]} Schema-validated configuration payload (full or partial form).
- @return {dict[str, dict[str, str]]} Section token to parameter token to non-default value, in canonical schema order; `{}` when every value equals its default.
- @satisfies REQ-049 REQ-050 REQ-051

### fn `def validate_config(payload: Any) -> None` (L225-279)
- @brief Validate a configuration payload against the schema.
- @details Strict subset validation (REQ-052): JSON object root; every present section key must be a schema-known token; every present section value must be a JSON object whose keys are schema-known parameter tokens and whose values are strings within the parameter enum. Schema-known entries absent from the payload resolve to their defaults elsewhere (REQ-052); the payload never enumerates defaults because the persisted form holds only non-default entries (REQ-049). Raises without mutation; callers reject the operation on error.
- @param payload {Any} Parsed JSON configuration payload.
- @return {None}
- @throws {ConfigError} On root-type mismatch, unknown section or parameter keys, non-object section values, or enum-membership mismatch; the message names the offending path.
- @satisfies REQ-049 REQ-052

### fn `def atomic_write_json(path: Path, payload: dict[str, Any]) -> None` (L280-333)
- @brief Persist a validated payload atomically (DES-014).
- @details Writes a same-directory temporary file, flushes and fsyncs it, preserves the prior target file mode, atomically replaces the target with `os.replace`, and fsyncs the parent directory where the platform supports it. The prior valid file survives any failure before the replace; on failure the temporary file is removed.
- @param path {Path} Target configuration file path.
- @param payload {dict[str, Any]} Schema-validated payload to store.
- @return {None}
- @throws {ConfigError} When directory creation or the write/replace sequence fails; the original file stays untouched.
- @post On success the file holds exactly the serialized payload with two-space indentation and a trailing newline.

### fn `def ensure_bootstrapped() -> None` (L334-359)
- @brief Create missing directories and initialize the empty file.
- @details Applicable configuration commands call this before executing. A missing configuration file initializes as an empty JSON object `{}` holding no entries: schema defaults are never persisted because the file stores exclusively non-default entries (DES-074, REQ-049, REQ-052). Never overwrites an existing file, valid or not; strict loaders surface invalid files as errors.
- @return {None}
- @throws {ConfigError} When directories cannot be created or the initial file cannot be written.
- @satisfies DES-074 REQ-049

### fn `def _read_payload() -> Any` `priv` (L360-382)
- @brief Read and parse the persisted configuration JSON document.
- @details Resolves `config_path`, requires an existing file, reads it as UTF-8 text, and parses the JSON document; every failure raises without returning a partial result (REQ-023).
- @return {Any} Parsed JSON payload.
- @throws {ConfigError} When the file is absent, unreadable, or malformed JSON.

### fn `def load_strict() -> dict[str, dict[str, str]]` (L383-397)
- @brief Load and strictly validate the global configuration.
- @details Reads the file selected by `config_path`, parses JSON, and applies `validate_config`; every failure raises instead of partially succeeding (REQ-022, REQ-023).
- @return {dict[str, dict[str, str]]} Validated configuration payload.
- @throws {ConfigError} When the file is absent, unreadable, malformed JSON, or schema-invalid.

### fn `def load_display() -> dict[str, dict[str, str]]` (L398-434)
- @brief Load the schema-shaped display view of the configuration.
- @details Read-only loader of the schema-driven `--print` and `--info` renderers (DES-010, DES-012): requires a JSON-object root, then projects the payload onto the schema. Content persisted by an older schema version never blocks rendering (TST-008): unknown sections and parameters are dropped, and schema branches or parameters missing from the file fall back to their schema defaults, so the result is always safe for the renderers' direct payload indexing. Unreadable, malformed, and non-object files remain hard failures (REQ-023).
- @return {dict[str, dict[str, str]]} Schema-shaped payload: section token to parameter token to current value (schema default when absent from the file).
- @throws {ConfigError} When the file is absent, unreadable, malformed JSON, or its root is not a JSON object.
- @satisfies DES-010 TST-008 REQ-019 REQ-023

### fn `def version_check_disabled() -> bool` (L435-459)
- @brief Report whether the automatic version check is disabled.
- @details Tolerant runtime reader (REQ-044): loads the schema-shaped display view and compares the `disable-version-check` value against the enabling enum token. An absent, unreadable, malformed, or non-object configuration file yields False (schema default: check enabled); unknown persisted keys are dropped by the loader, so stale-schema content never enables the suppression (REQ-042, TST-008).
- @return {bool} True only when `version_check:disable-version-check` equals the enabling enum token; False otherwise.
- @satisfies REQ-042 REQ-043 REQ-044

### fn `def resolve_segments(path: str) -> tuple[str, ...]` (L460-506)
- @brief Resolve a canonical configuration path against the schema.
- @details Case-sensitive colon-separated tokens (REQ-022). This schema defines exactly two depths: `Section` and `Section:Parameter`; no array or map parameters exist, so deeper segments and reserved operation tokens (`append`, `+`, `insert`) are rejected as unknown or misplaced.
- @param path {str} Raw canonical path from the CLI.
- @return {tuple[str, ...]} One or two resolved path tokens.
- @throws {ConfigError} On empty paths, empty tokens, unknown section or parameter tokens, and excessive depth; messages list valid alternatives.

### fn `def get_value(payload: dict[str, Any], segments: tuple[str, ...]) -> Any` (L507-540)
- @brief Extract the resolved value at a path, defaulting absents.
- @details Schema-known entries absent from the payload resolve to their schema default (REQ-052); depth 1 returns the default-completed section object, depth 2 the parameter value. The input payload is never mutated.
- @param payload {dict[str, Any]} Validated configuration payload (full or partial form).
- @param segments {tuple[str, ...]} Tokens from `resolve_segments`.
- @return {Any} Section dict copy for depth 1; parameter string for depth 2.
- @throws {ConfigError} On a defensive mismatch between the resolved segments and the schema (unreachable for `resolve_segments` output).
- @satisfies REQ-052

### fn `def parse_value(spec: ParamSpec, raw: str) -> str` (L541-560)
- @brief Parse a raw CLI operand into the schema type of `spec`.
- @details Selection parameters accept exactly one enum token; JSON quoting is not stripped, so quoted input is rejected (REQ-017 typed parsing before write).
- @param spec {ParamSpec} Target parameter descriptor.
- @param raw {str} Raw operand string from the CLI.
- @return {str} Validated enum token.
- @throws {ConfigError} When `raw` is not an allowed value; the message enumerates valid values.

### fn `def set_value(` (L561-564)

### fn `def unset_value(` (L608-610)
- @brief Apply a validated `--set` mutation and return the result.
- @details Depth 1 replaces the whole section with a parsed
schema-compatible JSON object; depth 2 parses the operand
into the parameter schema type (REQ-017). Absent schema
sections start from their schema defaults (REQ-052). The
resulting configuration is validated in full, then pruned
to the non-default persistable form (REQ-049, REQ-050,
REQ-051) before returning; the input payload is never
mutated.
- @param payload {dict[str, Any]} Current validated configuration.
- @param path {str} Raw canonical target path.
- @param raw {str} Raw value operand from the CLI.
- @return {dict[str, dict[str, str]]} New validated configuration
holding only non-default entries.
- @throws {ConfigError} On path, JSON, type, enum, or whole-config
validation failure; no persisted mutation occurs.
- @satisfies REQ-017 REQ-049 REQ-050 REQ-051 REQ-052

### fn `def operand_values(` (L641-645)
- @brief Apply a `--unset` restore-to-default mutation.
- @details Depth 1 restores all section parameter defaults; depth 2
restores one parameter default (REQ-018). Absent schema
sections start from their schema defaults (REQ-052). The
resulting configuration is validated, then pruned to the
non-default persistable form: restored entries leave the
payload (REQ-049, REQ-050, REQ-051); the input payload is
never mutated.
- @param payload {dict[str, Any]} Current validated configuration.
- @param path {str} Raw canonical target path.
- @return {dict[str, dict[str, str]]} New validated configuration
holding only non-default entries.
- @throws {ConfigError} On path resolution or validation failure.
- @satisfies REQ-018 REQ-049 REQ-050 REQ-051 REQ-052

### fn `def _usage_examples(flag: str) -> str` `priv` (L676-710)
- @brief Extract the operand tokens following one CLI flag.
- @brief Build schema-valid usage examples for one config flag.
- @details Operands are every token after the first flag occurrence;
the count must lie within `[minimum, maximum]`, otherwise a
usage diagnostic with complete canonical path examples is
raised (REQ-022).
- @details Examples derive from the first schema section so they always carry complete canonical paths and real schema-valid values (REQ-022); with an empty schema the generic `<Path>` placeholder documents that every path is rejected.
- @param args {list[str]} CLI argument tokens excluding program name.
- @param flag {str} Exact flag token to locate (e.g. `--set`).
- @param minimum {int} Minimum acceptable operand count.
- @param maximum {int} Maximum acceptable operand count.
- @param flag {str} Exact flag token (e.g. `--set`).
- @return {list[str]} Operand tokens in original order.
- @return {str} Semicolon-separated example command tails.
- @throws {ConfigError} When the operand count is out of range; the
message embeds schema-valid usage examples.

### fn `def _fail(error: ConfigError) -> int` `priv` (L711-723)
- @brief Report a configuration failure and yield the exit status.
- @details Diagnostics go to stderr with an `Error:` prefix; stdout stays untouched so no partial success output exists (REQ-023).
- @param error {ConfigError} Failure carrying the diagnostic message.
- @return {int} Always 1.

### fn `def handle_get(args: list[str]) -> int` (L724-746)
- @brief Execute `--get Path` (REQ-016).
- @details Bootstraps storage, loads strictly, resolves the canonical path with schema-known entries absent from the file resolved to their schema defaults (REQ-052), and prints the resolved value as one valid JSON document on stdout without decoration (JSON-quoted strings, objects for sections).
- @param args {list[str]} CLI argument tokens excluding program name.
- @return {int} 0 on success; 1 with a stderr diagnostic on failure.
- @satisfies REQ-016 REQ-052

### fn `def handle_set(args: list[str]) -> int` (L747-769)
- @brief Execute `--set Path Value` (REQ-017, DES-014).
- @details Parses Value into the schema type, validates the entire resulting configuration, prunes default-equal entries (REQ-049, REQ-050, REQ-051), and persists the non-default delta atomically; success is silent and any rejection leaves the stored file untouched.
- @param args {list[str]} CLI argument tokens excluding program name.
- @return {int} 0 on success; 1 with a stderr diagnostic on failure.
- @satisfies REQ-017 REQ-049 DES-014

### fn `def handle_unset(args: list[str]) -> int` (L770-791)
- @brief Execute `--unset Path` (REQ-018, DES-014).
- @details Restores the targeted parameter or section to schema defaults, prunes the restored default-equal entries from the persisted payload (REQ-049, REQ-050, REQ-051), and persists atomically; success is silent.
- @param args {list[str]} CLI argument tokens excluding program name.
- @return {int} 0 on success; 1 with a stderr diagnostic on failure.
- @satisfies REQ-018 REQ-049 DES-014

### fn `def handle_print_raw(args: list[str]) -> int` (L792-811)
- @brief Execute `--print-raw` (REQ-021).
- @details Emits the exact bytes of the global configuration JSON file without parsing, reformatting, headings, or trailing text; no tree formatting is ever applied (on-disk debugging view).
- @param args {list[str]} CLI argument tokens excluding program name.
- @return {int} 0 on success; 1 with a stderr diagnostic on failure.

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`ParamSpec`|class|pub|38-64|class ParamSpec|
|`ParamSpec.constraints`|fn|pub|57-64|def constraints(self) -> str|
|`SectionSpec`|class|pub|66-91|class SectionSpec|
|`SectionSpec.param`|fn|pub|80-91|def param(self, token: str) -> ParamSpec | None|
|`section`|fn|pub|141-155|def section(token: str) -> SectionSpec | None|
|`ConfigError`|class|pub|156-164|class ConfigError(Exception)|
|`config_path`|fn|pub|165-179|def config_path() -> Path|
|`default_config`|fn|pub|180-193|def default_config() -> dict[str, dict[str, str]]|
|`prune_defaults`|fn|pub|194-224|def prune_defaults(payload: dict[str, Any]) -> dict[str, ...|
|`validate_config`|fn|pub|225-279|def validate_config(payload: Any) -> None|
|`atomic_write_json`|fn|pub|280-333|def atomic_write_json(path: Path, payload: dict[str, Any]...|
|`ensure_bootstrapped`|fn|pub|334-359|def ensure_bootstrapped() -> None|
|`_read_payload`|fn|priv|360-382|def _read_payload() -> Any|
|`load_strict`|fn|pub|383-397|def load_strict() -> dict[str, dict[str, str]]|
|`load_display`|fn|pub|398-434|def load_display() -> dict[str, dict[str, str]]|
|`version_check_disabled`|fn|pub|435-459|def version_check_disabled() -> bool|
|`resolve_segments`|fn|pub|460-506|def resolve_segments(path: str) -> tuple[str, ...]|
|`get_value`|fn|pub|507-540|def get_value(payload: dict[str, Any], segments: tuple[st...|
|`parse_value`|fn|pub|541-560|def parse_value(spec: ParamSpec, raw: str) -> str|
|`set_value`|fn|pub|561-564|def set_value(|
|`unset_value`|fn|pub|608-610|def unset_value(|
|`operand_values`|fn|pub|641-645|def operand_values(|
|`_usage_examples`|fn|priv|676-710|def _usage_examples(flag: str) -> str|
|`_fail`|fn|priv|711-723|def _fail(error: ConfigError) -> int|
|`handle_get`|fn|pub|724-746|def handle_get(args: list[str]) -> int|
|`handle_set`|fn|pub|747-769|def handle_set(args: list[str]) -> int|
|`handle_unset`|fn|pub|770-791|def handle_unset(args: list[str]) -> int|
|`handle_print_raw`|fn|pub|792-811|def handle_print_raw(args: list[str]) -> int|


---

# config_render.py | Python | 505L | 18 symbols | 6 imports | 42 comments
> Path: `src/githubtemplateastraluv/config_render.py`

## Imports
```
import json
import sys
import unicodedata
from dataclasses import dataclass, field
from typing import Any
from githubtemplateastraluv import colors, config
```

## Definitions

### class `class ConfigNode` `@dataclass` (L38-59)
- @brief Typed tree node of one real configuration element.
- @details `kind` distinguishes section/dictionary branches from parameters; `children` holds only real configuration nodes while metadata and tables live in `details` as logical text lines (never rendered with structural edge markers).

### fn `def display_width(text: str) -> int` (L60-78)
- @brief Measure the terminal display width of a string.
- @details Combining characters count zero; East Asian wide and fullwidth characters count two; all others count one.
- @param text {str} Text to measure.
- @return {int} Display width in terminal cells.

### fn `def format_table(headers: list[str], rows: list[list[str]]) -> list[str]` (L79-140)
- @brief Render a rectangular box-drawing table (DES-013).
- @details Column widths derive from the maximum display width of the header and all cells plus one space of padding on each side; every border and row shares identical column boundaries, so `┬`, `┼`, and `┴` align vertically with the `│` separators. Glyph contract (DES-053..DES-056): rounded outer corners `╭`/`╮`/`╰`/`╯`; single-line borders built from `─` with `┬`/`┴` top/bottom junctions and `├`/`┼`/`┤` row-separator junctions; double-line header separator `╞═..╪..═╡` between the header row and the content rows.
- @param headers {list[str]} Column header cells.
- @param rows {list[list[str]]} Data rows, each with len(headers) cells.
- @return {list[str]} Physical table lines (borders and rows).
- @satisfies DES-013, DES-053, DES-054, DES-055, DES-056

### fn `def border(left: str, horizontal: str, middle: str, right: str) -> str` (L103-115)
- @brief Render a rectangular box-drawing table (DES-013).
- @brief Render one horizontal border line.
- @details Column widths derive from the maximum display width of the
header and all cells plus one space of padding on each side;
every border and row shares identical column boundaries, so
`┬`, `┼`, and `┴` align vertically with the `│` separators.
Glyph contract (DES-053..DES-056): rounded outer corners
`╭`/`╮`/`╰`/`╯`; single-line borders built from `─` with
`┬`/`┴` top/bottom junctions and `├`/`┼`/`┤` row-separator
junctions; double-line header separator `╞═..╪..═╡` between
the header row and the content rows.
- @param headers {list[str]} Column header cells.
- @param rows {list[list[str]]} Data rows, each with len(headers) cells.
- @param left {str} Left corner glyph.
- @param horizontal {str} Horizontal fill glyph: `─` for single lines, `═` for the double header separator.
- @param middle {str} Column junction glyph.
- @param right {str} Right corner glyph.
- @return {list[str]} Physical table lines (borders and rows).
- @return {str} Complete border line.
- @satisfies DES-013, DES-053, DES-054, DES-055, DES-056

### fn `def data_row(cells: list[str]) -> str` (L116-127)
- @brief Render one padded data row line.
- @param cells {list[str]} Row cells; display-padded to column width.
- @return {str} Complete row line sharing the border boundaries.

### fn `def render_tree(root: ConfigNode) -> str` (L141-169)
- @brief Render a node hierarchy with the canonical prefix algorithm.
- @details Implements the normative traversal: the display root prints without a marker and its attached details use a four-space indent; every real child receives exactly one `├── `/`└── ` edge preceded by one four-character segment per ancestor that has a later sibling; attached details prepend the same ancestor segments plus exactly one own continuation segment (`│ ` when the node has a later sibling, four spaces otherwise). Detail lines never carry structural edge markers and never add structural depth (DES-012).
- @param root {ConfigNode} Display root (virtual root or requested subtree root).
- @return {str} Complete multi-line rendering without trailing newline.

### fn `def _emit_node(` `priv` (L170-174)

### fn `def _selection_rows(param: config.ParamSpec, current: str) -> list[list[str]]` `priv` (L205-217)
- @brief Emit one real node, its details, then its child nodes.
- @brief Build `Sel | Value` rows with exactly one active marker.
- @details Recursive worker of `render_tree`; `ancestor_has_next` holds
one entry per actual ancestor recording whether that
ancestor has a later sibling (REQ-019 connector grammar).
- @param node {ConfigNode} Real configuration node to emit.
- @param ancestor_has_next {list[bool]} Later-sibling flags of ancestors.
- @param is_last {bool} True when `node` is the final sibling at depth.
- @param lines {list[str]} Output accumulator, mutated in place.
- @param param {config.ParamSpec} Selection parameter descriptor.
- @param current {str} Active value token.
- @return {None}
- @return {list[list[str]]} One `[*]` row and `[ ]` rows in enum order.

### fn `def _color_meaning(token: str) -> str` `priv` (L218-236)
- @brief Build the Meaning cell text for one enum token.
- @details Tokens present in `colors.PALETTE` (REQ-040) render the ANSI SGR code and color name; non-palette tokens degrade to a neutral `-` cell so the Allowed Values table stays schema-generic for every Selection parameter (DES-010).
- @param token {str} Selection enum token of the documented parameter.
- @return {str} `ANSI SGR <code> (<color name>)` for palette tokens; `-` otherwise.
- @satisfies DES-010 REQ-042

### fn `def _build_print_section(` `priv` (L237-239)

### fn `def _build_print_parameter(` `priv` (L264-267)
- @brief Build a `--print` node for one section with parameter children.
- @param section {config.SectionSpec} Section schema descriptor.
- @param payload {dict[str, Any]} Current configuration values.
- @return {ConfigNode} Section node carrying parameter child nodes.

### fn `def _build_info_section(section: config.SectionSpec) -> ConfigNode` `priv` (L295-325)
- @brief Build a `--print` node for one selection parameter.
- @brief Build an `--info` node for one fixed-schema section.
- @details Heading shows `Token = <JSON value>` plus `(default)` or
`(custom | default: <JSON default>)`; the attached
`Sel | Value` table lists exactly one `[*]` active row
(REQ-019).
- @details Metadata precedes real children: a complete `Full overwrite` command with a schema-valid sample object and a complete `Reset block` command (REQ-020).
- @param section {config.SectionSpec} Owning section descriptor.
- @param param {config.ParamSpec} Parameter schema descriptor.
- @param value {str} Current value token.
- @param section {config.SectionSpec} Section schema descriptor.
- @return {ConfigNode} Parameter node with table detail lines.
- @return {ConfigNode} Section node with metadata details and children.

### fn `def _build_info_parameter(` `priv` (L326-328)

### fn `def build_print_root(` (L374-376)
- @brief Build an `--info` node for one selection parameter.
- @details Heading reads `Token - [Type: constraints] description`;
attached details are the Default line with its restore
command, a complete shell-valid `Set cmd` using a real
schema-valid example value, and the `Allowed Values` table
(REQ-020).
- @param section {config.SectionSpec} Owning section descriptor.
- @param param {config.ParamSpec} Parameter schema descriptor.
- @return {ConfigNode} Parameter node with documentation details.

### fn `def build_info_root(payload: dict[str, Any], path: str | None) -> ConfigNode` (L416-448)
- @brief Build the display root for `--print`.
- @brief Build the display root for `--info`.
- @details Without a path the virtual `Application_Configuration` root
carries the schema sections as children; with a canonical
path the requested node becomes the unconnected display root
followed by its real descendants, without invented ancestors
(REQ-019).
- @details Same node set as `--print` with documentation heading and detail formatters; a requested path renders that node as the unconnected display root with its descendants (REQ-020).
- @param payload {dict[str, Any]} Current validated configuration.
- @param path {str | None} Raw canonical path or None for whole tree.
- @param payload {dict[str, Any]} Current validated configuration.
- @param path {str | None} Raw canonical path or None for whole schema.
- @return {ConfigNode} Display root node.
- @return {ConfigNode} Display root node.
- @satisfies DES-058
- @satisfies DES-058

### fn `def _fail(error: config.ConfigError) -> int` `priv` (L449-458)
- @brief Report a rendering-command failure on stderr.
- @param error {config.ConfigError} Failure carrying the diagnostic.
- @return {int} Always 1 (REQ-023).

### fn `def handle_print(args: list[str]) -> int` (L459-483)
- @brief Execute `--print [Path]` (REQ-019).
- @details Bootstraps storage, loads the schema-shaped display view via `config.load_display` so content persisted by an older schema version never blocks rendering (DES-010, TST-008), builds the display tree, and prints the rendering on stdout; genuine failures (absent, unreadable, malformed JSON, or non-object file; invalid operands or paths) print nothing on stdout and report one stderr diagnostic with exit 1 (REQ-023).
- @param args {list[str]} CLI argument tokens excluding program name.
- @return {int} 0 on success; 1 on failure.

### fn `def handle_info(args: list[str]) -> int` (L484-505)
- @brief Execute `--info [Path]` (REQ-020).
- @details Shares the renderer with `--print` and loads the same schema-shaped display view via `config.load_display` so content persisted by an older schema version never blocks rendering (DES-010, TST-008); renders schema documentation with defaults and complete command examples; genuine failures print nothing on stdout and report one stderr diagnostic with exit 1 (REQ-023).
- @param args {list[str]} CLI argument tokens excluding program name.
- @return {int} 0 on success; 1 on failure.

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`ConfigNode`|class|pub|38-59|class ConfigNode|
|`display_width`|fn|pub|60-78|def display_width(text: str) -> int|
|`format_table`|fn|pub|79-140|def format_table(headers: list[str], rows: list[list[str]...|
|`border`|fn|pub|103-115|def border(left: str, horizontal: str, middle: str, right...|
|`data_row`|fn|pub|116-127|def data_row(cells: list[str]) -> str|
|`render_tree`|fn|pub|141-169|def render_tree(root: ConfigNode) -> str|
|`_emit_node`|fn|priv|170-174|def _emit_node(|
|`_selection_rows`|fn|priv|205-217|def _selection_rows(param: config.ParamSpec, current: str...|
|`_color_meaning`|fn|priv|218-236|def _color_meaning(token: str) -> str|
|`_build_print_section`|fn|priv|237-239|def _build_print_section(|
|`_build_print_parameter`|fn|priv|264-267|def _build_print_parameter(|
|`_build_info_section`|fn|priv|295-325|def _build_info_section(section: config.SectionSpec) -> C...|
|`_build_info_parameter`|fn|priv|326-328|def _build_info_parameter(|
|`build_print_root`|fn|pub|374-376|def build_print_root(|
|`build_info_root`|fn|pub|416-448|def build_info_root(payload: dict[str, Any], path: str | ...|
|`_fail`|fn|priv|449-458|def _fail(error: config.ConfigError) -> int|
|`handle_print`|fn|pub|459-483|def handle_print(args: list[str]) -> int|
|`handle_info`|fn|pub|484-505|def handle_info(args: list[str]) -> int|


---

# core.py | Python | 83L | 1 symbols | 2 imports | 11 comments
> Path: `src/githubtemplateastraluv/core.py`

## Imports
```
import sys
from githubtemplateastraluv import (
```

## Definitions

### fn `def main(argv: list[str] | None = None) -> int` (L23-83)
- @brief Execute the gated version check, then dispatch commands.
- @details Dispatch order: `--help` or no arguments -> help screen; `--ver` / `--version` -> aligned three-row version report fetching PyPI and GitHub with the gate bypassed (REQ-002, REQ-027..REQ-031); then `--upgrade`, optionally with the `--develop` source modifier selecting the GitHub development source (REQ-032..REQ-034) and the `--force` auxiliary modifier forcing the full re-download and reinstallation (REQ-035..REQ-038); then `--uninstall`; then the additive configuration CLI commands `--get`, `--set`, `--unset`, `--print-raw`, `--print`, `--info` (PRJ-006); unknown input falls back to the help screen. Non-forced invocations execute the gated PyPI check before dispatch (REQ-007), suppressed entirely when the configuration switch `version_check:disable-version-check` is enabled (REQ-043) and always restored when the configuration is unreadable or missing (REQ-044); `--ver` / `--version` bypass both the gate and the switch (REQ-045). Existing management dispatch and observable behavior are unchanged by the configuration branches (REQ-016..REQ-021).
- @param argv {list[str] | None} CLI arguments excluding the program name; None resolves to `sys.argv[1:]`.
- @return {int} Process exit code: 0 on handled dispatch, or the return code of the spawned `uv` subprocess for `--upgrade` `--uninstall`, or 1 for configuration CLI failures (REQ-023).
- @satisfies REQ-001 REQ-002 REQ-007 REQ-016 REQ-017 REQ-018 REQ-019 REQ-020 REQ-021 REQ-027 REQ-028 REQ-029 REQ-030 REQ-031 REQ-032 REQ-033 REQ-034 REQ-035 REQ-036 REQ-037 REQ-038 REQ-042 REQ-043 REQ-044 REQ-045 A-06 PRJ-006

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`main`|fn|pub|23-83|def main(argv: list[str] | None = None) -> int|


---

# management.py | Python | 282L | 13 symbols | 2 imports | 51 comments
> Path: `src/githubtemplateastraluv/management.py`

## Imports
```
import subprocess  # nosec B404 - subprocess is the mandated uv delegation mechanism (REQ-003, REQ-005, CTN-009).
import sys
```

## Definitions

- var `PROGRAM_NAME = "githubtemplateastraluv"` (L12)
- @brief Canonical program name used across help text and uv commands.
- var `UPGRADE_COMMAND = [` (L22)
- var `UPGRADE_FORCE_COMMAND = [` (L38)
- var `UPGRADE_DEVELOP_COMMAND = [` (L57)
- var `UPGRADE_DEVELOP_FORCE_COMMAND = [` (L74)
- var `UNINSTALL_COMMAND = ["uv", "tool", "uninstall", "githubtemplateastraluv"]` (L90)
### fn `def is_linux() -> bool` (L96-107)
- @brief Flag column width keeping management help lines aligned.
- @brief Report whether the current operating system is Linux.
- @details `sys.platform` prefix check (covers `linux` and historical `linux2` values); all other platforms take the manual-command branch (A-09).
- @return {bool} True on Linux, False otherwise.
- @satisfies A-09 CTN-009

### fn `def _management_entry(flag: str, description: str) -> str` `priv` (L108-118)
- @brief Render one aligned help-screen entry line.
- @param flag {str} Command or option flag (e.g. `--upgrade`).
- @param description {str} Description text placed after the dash.
- @return {str} Line matching the REQ-001 template alignment.
- @satisfies REQ-001 REQ-039

### fn `def _upgrade_command(develop: bool, force: bool) -> list[str]` `priv` (L119-141)
- @brief Select the exact upgrade argv for the requested variant.
- @details Mapping mandated by the SRS: `(False, False)` -> UPGRADE_COMMAND (REQ-003), `(False, True)` -> UPGRADE_FORCE_COMMAND (REQ-035), `(True, False)` -> UPGRADE_DEVELOP_COMMAND (REQ-032), `(True, True)` -> UPGRADE_DEVELOP_FORCE_COMMAND (REQ-036). `--force` is applied only when `force` is True; non-forced variants execute their argv without `--force` (REQ-037).
- @param develop {bool} True selects the GitHub development source.
- @param force {bool} True selects the forced reinstallation variant.
- @return {list[str]} Exact argv of the requested upgrade variant.
- @satisfies REQ-003 REQ-032 REQ-035 REQ-036 REQ-037

### fn `def build_help_text(version: str) -> str` (L142-219)
- @brief Render the full help screen text (REQ-001 template).
- @details The literal `(x.y.z)` slot of the template receives the installed version (A-01); the `Management Commands:` section lists every management command, the `Configuration Commands:` section lists every configuration command (REQ-039), and the `Options:` section documents the `--develop` and `--force` modifiers of `--upgrade`.
- @param version {str} Installed version in `x.y.z` format.
- @return {str} Help text without trailing newline; the caller prints it.
- @satisfies REQ-001 REQ-039 A-01 A-02

### fn `def print_help(version: str) -> int` (L220-230)
- @brief Print the full help screen to stdout.
- @param version {str} Installed version in `x.y.z` format.
- @return {int} Always 0.
- @satisfies REQ-001 PRJ-005

### fn `def cmd_upgrade(develop: bool = False, force: bool = False) -> int` (L231-265)
- @brief Upgrade the tool via `uv` on Linux.
- @details On Linux the exact argv selected by `develop` and `force` executes through subprocess and its exit code propagates: UPGRADE_COMMAND for the PyPI reinstallation lifting exact receipt pins (REQ-003), UPGRADE_FORCE_COMMAND for the forced PyPI reinstallation (REQ-035), UPGRADE_DEVELOP_COMMAND for the GitHub development reinstall (REQ-032), and UPGRADE_DEVELOP_FORCE_COMMAND for the forced development reinstallation (REQ-036); `--force` applies only when `force` is True (REQ-037). On any other OS no process spawns; a warning plus the matching manual command print instead (REQ-004, REQ-033).
- @param develop {bool} True selects the GitHub development source (`--upgrade --develop`); False selects the PyPI source (default).
- @param force {bool} True selects the forced full re-download and reinstallation variant (`--upgrade --force`, REQ-037); False executes the standard process without any forcing option.
- @return {int} 0 on manual fallback or successful subprocess; otherwise the `uv` process exit code.
- @satisfies REQ-003 REQ-004 REQ-032 REQ-033 REQ-035 REQ-036 REQ-037 CTN-009

### fn `def cmd_uninstall() -> int` (L266-282)
- @brief Uninstall the tool via `uv tool uninstall` on Linux.
- @details On Linux the exact UNINSTALL_COMMAND argv executes through subprocess and its exit code propagates. On any other OS no process spawns; a warning plus the manual command print instead (REQ-006).
- @return {int} 0 on manual fallback or successful subprocess; otherwise the `uv` process exit code.
- @satisfies REQ-005 REQ-006 CTN-009

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`PROGRAM_NAME`|var|pub|12||
|`UPGRADE_COMMAND`|var|pub|22||
|`UPGRADE_FORCE_COMMAND`|var|pub|38||
|`UPGRADE_DEVELOP_COMMAND`|var|pub|57||
|`UPGRADE_DEVELOP_FORCE_COMMAND`|var|pub|74||
|`UNINSTALL_COMMAND`|var|pub|90||
|`is_linux`|fn|pub|96-107|def is_linux() -> bool|
|`_management_entry`|fn|priv|108-118|def _management_entry(flag: str, description: str) -> str|
|`_upgrade_command`|fn|priv|119-141|def _upgrade_command(develop: bool, force: bool) -> list[...|
|`build_help_text`|fn|pub|142-219|def build_help_text(version: str) -> str|
|`print_help`|fn|pub|220-230|def print_help(version: str) -> int|
|`cmd_upgrade`|fn|pub|231-265|def cmd_upgrade(develop: bool = False, force: bool = Fals...|
|`cmd_uninstall`|fn|pub|266-282|def cmd_uninstall() -> int|


---

# version_check.py | Python | 416L | 14 symbols | 8 imports | 46 comments
> Path: `src/githubtemplateastraluv/version_check.py`

## Imports
```
import json
import os
import time
import urllib.error
import urllib.request
from pathlib import Path
from typing import Any
from githubtemplateastraluv import colors
```

## Definitions

### fn `def _cache_path() -> Path` `priv` (L64-78)
- @brief Placeholder replacing the version of a failed report source
- @brief Resolve the absolute cache file path from `$HOME`.
- @details Prefers the `HOME` environment variable (CTN-008); falls back to `Path.home()` when unset. Does not create directories.
- @return {Path} Absolute cache file path.
- @satisfies DES-007 CTN-008

### fn `def _read_cache(path: Path) -> dict[str, Any] | None` `priv` (L79-95)
- @brief Load the idle-time cache JSON document.
- @details Returns None when the file is absent, unreadable, unparsable, or not a JSON object; callers treat None as cache-miss.
- @param path {Path} Cache file path.
- @return {dict[str, Any] | None} Parsed cache payload or None.
- @satisfies REQ-008

### fn `def _human_timestamp(epoch_seconds: float) -> str` `priv` (L96-104)
- @brief Format an epoch value as UTC ISO-8601.
- @param epoch_seconds {float} Epoch seconds to render.
- @return {str} Timestamp shaped `YYYY-MM-DDTHH:MM:SSZ`.

### fn `def _write_cache(` `priv` (L105-108)

### fn `def _gate_allows_request(` `priv` (L143-145)
- @brief Persist the four-field idle-time cache document.
- @details Creates missing parent directories. Field names follow
A-03. Persistence is best effort (REQ-046): any OSError
from directory creation or the file write is swallowed
silently, so a failing cache write never aborts the CLI,
never prints, and never changes the dispatch path; the
next gate evaluation simply treats the cache as a miss.
- @param path {Path} Cache file path.
- @param check_epoch {float} Epoch seconds of the check attempt.
- @param idle_delay_seconds {int} Idle-delay applied after this check.
- @return {None}
- @satisfies REQ-010 REQ-011 REQ-046 DES-007
- @post On write success the file holds exactly four fields:
last_check_epoch, last_check_human, idle_time_epoch,
idle_time_human; on write failure the prior cache state
survives as-is and callers continue normally.

### fn `def _parse_version(version: str) -> tuple[int, ...]` `priv` (L164-188)
- @brief Evaluate the idle-time request gate.
- @brief Parse a dotted version string into a comparable tuple.
- @details Gate opens on cache-miss (None), non-numeric idle_time_epoch,
or `now_epoch >= idle_time_epoch`; otherwise it stays closed.
- @details Strips one leading `v`/`V` prefix, then maps every dot-separated component to its leading ASCII-digit value (REQ-047): `0.0.7rc1` -> (0, 0, 7); a component without leading digits evaluates as 0. Tolerant parsing never raises, so no published version string is ever reported as a check failure. Complexity: O(len(version)).
- @param cache {dict[str, Any] | None} Parsed cache payload or None.
- @param now_epoch {float} Current epoch seconds.
- @param version {str} Version or release tag (e.g. `v1.2.3rc1`).
- @return {bool} True when an HTTPS request is permitted.
- @return {tuple[int, ...]} Comparable component tuple.
- @satisfies REQ-008
- @satisfies REQ-047

### fn `def _fetch_latest_pypi_version() -> str` `priv` (L189-212)
- @brief GET the PyPI JSON payload and extract the latest version.
- @details Sends a plain GET to the PyPI JSON API; no Accept header is required. Payload shape: `{"info": {"version": "x.y.z"}}`.
- @return {str} Latest published version in `x.y.z` format.
- @throws {urllib.error.URLError} On HTTP and network failures; includes HTTPError carrying the status code (e.g. 429, 503).
- @throws {TimeoutError} On the 2-second timeout expiry.
- @throws {ValueError} On unparsable payload or missing version.
- @satisfies REQ-009 REQ-028 CTN-006

### fn `def _fetch_latest_github_version() -> str` `priv` (L213-240)
- @brief GET the latest GitHub release payload and extract its version.
- @details Strips one leading `v`/`V` prefix from `tag_name`; the returned value is the latest release tag of any branch; the `--upgrade --develop` variant installs the `develop` branch head instead (REQ-032), so the two versions MAY differ.
- @return {str} Latest release version in `x.y.z` format.
- @throws {urllib.error.URLError} On HTTP and network failures; includes HTTPError carrying the status code (e.g. 429, 503).
- @throws {TimeoutError} On the 2-second timeout expiry.
- @throws {ValueError} On unparsable payload or missing tag_name.
- @satisfies REQ-029 CTN-006

### fn `def _format_report_row(label: str, value: str) -> str` `priv` (L241-251)
- @brief Render one report row with the label padded to 17 columns.
- @param label {str} Row label (e.g. `Latest @ PyPI`).
- @param value {str} Version string or `unknown (<reason>)` placeholder.
- @return {str} Row shaped `<label padded to 17> : <value>` (REQ-027).
- @satisfies REQ-027

### fn `def _unknown_value(reason: str) -> str` `priv` (L252-267)
- @brief Render the failed-source placeholder with its reason.
- @details REQ-030 mandates the `unknown (<reason>)` shape, where `<reason>` names the actually encountered error (e.g. an HTTP 403/404 rate-limit response or a timeout); an empty reason degrades to the bare `unknown` placeholder.
- @param reason {str} String rendering of the encountered error.
- @return {str} `unknown (<reason>)`, or `unknown` when reason is empty.
- @satisfies REQ-030

### fn `def _print_colored(color: str, message: str) -> None` `priv` (L268-278)
- @brief Print a message wrapped in an ANSI color prefix and reset.
- @param color {str} ANSI SGR prefix (bright green or bright red).
- @param message {str} Plain-text message content.
- @return {None}
- @satisfies DES-008

### fn `def _report_failure(` `priv` (L279-282)

### fn `def run_version_check(installed_version: str, force: bool = False) -> None` (L297-344)
- @brief Emit the failure note and write the 86400 s cache.
- @brief Execute the gated (or forced) online version check on PyPI.
- @details The note renders with the hardcoded error color (REQ-026).
- @details Flow: cache read -> gate evaluation (skipped when `force`) -> PyPI JSON fetch -> version compare -> notify -> cache write. Notification colors come from the hardcoded embedded color JSON (REQ-026, REQ-040). Success always refreshes the cache with the 3600 s idle-delay (REQ-013, A-04); fetch or parse failures print the hardcoded error note and back off 86400 s (REQ-014, REQ-015, A-05). The call always returns normally; callers continue parsing (A-06).
- @param check_epoch {float} Epoch seconds of the failed attempt.
- @param error {BaseException} Encountered error rendered in the note.
- @param color {str} ANSI SGR prefix for the failure note.
- @param installed_version {str} Installed version in `x.y.z` format.
- @param force {bool} True bypasses the idle-time gate (REQ-002, REQ-007).
- @return {None}
- @return {None}
- @note The caller in `core.main` suppresses this call when the configuration switch `version_check:disable-version-check` is enabled (REQ-043); `--ver` / `--version` run the report instead and stay active regardless of the switch (REQ-045).
- @satisfies REQ-014 REQ-015 REQ-026 REQ-046 A-05
- @satisfies REQ-007 REQ-008 REQ-009 REQ-010 REQ-011 REQ-012 REQ-013 REQ-014 REQ-015 REQ-026 REQ-046 REQ-047

### fn `def run_version_report(installed_version: str) -> None` (L345-416)
- @brief Execute the forced dual-source version report (`--ver`).
- @details Flow: fetch PyPI -> fetch GitHub -> emit the three aligned rows. Each failed fetch emits one bright red note naming the failed source with the hardcoded error color (REQ-030) and its row prints `unknown (<reason>)`, carrying the actually encountered error, in place of the version (REQ-030). Rows print in order: installed, PyPI, GitHub; version columns aligned via a 17-character label pad (REQ-027). The GitHub row shows the latest release tag stripped of its `v` prefix (REQ-029); `--upgrade --develop` installs the `develop` branch head (REQ-032), so the row value MAY differ from it. The idle-time gate and cache file are bypassed (REQ-002); the cache write follows the PyPI outcome only: 3600 s on success, 86400 s on failure (REQ-031). The call always returns normally (A-06).
- @param installed_version {str} Installed version in `x.y.z` format.
- @return {None}
- @satisfies REQ-002 REQ-027 REQ-028 REQ-029 REQ-030 REQ-031 REQ-026 REQ-046

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`_cache_path`|fn|priv|64-78|def _cache_path() -> Path|
|`_read_cache`|fn|priv|79-95|def _read_cache(path: Path) -> dict[str, Any] | None|
|`_human_timestamp`|fn|priv|96-104|def _human_timestamp(epoch_seconds: float) -> str|
|`_write_cache`|fn|priv|105-108|def _write_cache(|
|`_gate_allows_request`|fn|priv|143-145|def _gate_allows_request(|
|`_parse_version`|fn|priv|164-188|def _parse_version(version: str) -> tuple[int, ...]|
|`_fetch_latest_pypi_version`|fn|priv|189-212|def _fetch_latest_pypi_version() -> str|
|`_fetch_latest_github_version`|fn|priv|213-240|def _fetch_latest_github_version() -> str|
|`_format_report_row`|fn|priv|241-251|def _format_report_row(label: str, value: str) -> str|
|`_unknown_value`|fn|priv|252-267|def _unknown_value(reason: str) -> str|
|`_print_colored`|fn|priv|268-278|def _print_colored(color: str, message: str) -> None|
|`_report_failure`|fn|priv|279-282|def _report_failure(|
|`run_version_check`|fn|pub|297-344|def run_version_check(installed_version: str, force: bool...|
|`run_version_report`|fn|pub|345-416|def run_version_report(installed_version: str) -> None|


---

# __init__.py | Python | 13L | 0 symbols | 1 imports | 7 comments
> Path: `src/templateastraluv/__init__.py`

## Imports
```
from .core import main
```


---

# __main__.py | Python | 11L | 0 symbols | 2 imports | 5 comments
> Path: `src/templateastraluv/__main__.py`

## Imports
```
import sys
from .core import main
```


---

# core.py | Python | 15L | 1 symbols | 0 imports | 5 comments
> Path: `src/templateastraluv/core.py`

## Definitions

### fn `def main() -> int` (L7-15)
- @brief Core command dispatch and githubtemplateastraluv CLI runtime orchestration.
- @brief Scaffold dispatcher placeholder of the renamed skeleton copy.
- @details Provides command routing, repository diagnostics, changelog/version workflows, and process wrappers.
- @details Keeps the skeleton schema imports (`from .core import main`) resolvable; the distributed CLI implementation lives in `src/githubtemplateastraluv/`.
- @return {int} Always 0.

## Symbol Index
|Symbol|Kind|Vis|Lines|Sig|
|---|---|---|---|---|
|`main`|fn|pub|7-15|def main() -> int|

