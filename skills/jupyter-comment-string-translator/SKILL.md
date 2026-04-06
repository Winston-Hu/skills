---
name: jupyter-comment-string-translator
description: Translate Chinese text in Jupyter notebooks into English. Use this whenever the user wants to convert Chinese comments, markdown, docstrings, or user-facing strings such as print messages in a .ipynb file to English without changing code behavior, variable names, file paths, package names, shell commands, or notebook structure.
---

# Jupyter Comment And String Translator

Translate only human-readable Chinese text inside a `.ipynb` notebook. Preserve code behavior exactly.

Default behavior: create a translated copy of the notebook and do not overwrite the original file unless the user explicitly asks for in-place editing.

## What to translate

Translate Chinese text in these places:

- Markdown cells
- Python comments beginning with `#`
- Docstrings
- User-facing string literals, including:
  - `print(...)`
  - logging messages
  - plot titles
  - axis labels
  - legends
  - captions
  - status messages

## What not to change

Do not modify any of the following unless the user explicitly asks:

- Code logic
- Execution order
- Variable names
- Function names
- Class names
- Module names
- Package names
- Import statements
- File paths
- URLs
- Shell commands such as `!git`, `%pip`, `%cd`
- JSON keys or schema fields used programmatically

If a line mixes code tokens and Chinese text, translate only the Chinese text and preserve the surrounding syntax exactly.

## Editing workflow

1. Read the notebook as JSON.
2. Iterate through each cell in order.
3. For markdown cells, translate the Chinese prose into concise natural English.
4. For code cells, translate only human-readable Chinese text:
   - comments
   - docstrings
   - display strings
5. Preserve escaping, indentation, and newline structure.
6. Write the modified notebook back as valid `.ipynb` JSON.
7. By default, save to a sibling copy whose filename appends `_en` before `.ipynb`.

Example:
- `SegTTA_UMD.ipynb` -> `SegTTA_UMD_en.ipynb`

## Execution behavior

- Act directly without asking for plan confirmation or intermediate approval.
- Do not ask the user to confirm obvious translation choices.
- Only pause and ask if blocked by tool permissions or by a real ambiguity that could change code behavior.
- Prefer completing the full notebook translation in one pass and then reporting the result.

## Translation style

- Prefer natural technical English over literal word-for-word translation.
- Keep translations concise.
- Preserve placeholders and formatting tokens such as `{}`, `%s`, `:.2f`, and `\n`.
- Preserve technical terms that are already in English.
- When Chinese text names a metric, algorithm, or class, translate it in the most standard ML or engineering wording.

## Safety checks

Before saving:

- Confirm no code identifiers were renamed.
- Confirm notebook JSON structure is unchanged apart from translated text.
- Confirm strings used in file paths or commands were not accidentally translated.
- If a string is ambiguous and might affect behavior, leave it unchanged and report it.

## Output

After editing, report:

- The source notebook path
- The output notebook path
- How many cells were changed
- The kinds of content translated
- Any ambiguous text left unchanged
