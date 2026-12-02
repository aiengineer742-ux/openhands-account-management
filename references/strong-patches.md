# Strong patches without an apply_patch tool

## 1. Definition

A strong patch is:

- **Minimal** — one logical change, smallest possible diff.
- **Uniquely anchored** — the match cannot hit the wrong place.
- **Verified** — read back and checked by a test, type check, or diff.
- **Reversible** — one command restores the previous state.
- **Idempotent** — running it twice does not corrupt the file.

The default OpenHands runtime has `terminal`, `file_editor`, and `task_tracker` (plus `switch_llm` at the SDK layer). `apply_patch` exists in the SDK but is not in the default tool set, so use `file_editor` or shell tools.

## 2. Choose the mechanism

| Situation | Use |
|---|---|
| One known block in one file | `file_editor str_replace` |
| New file | `file_editor create` |
| Add a line at a known position | `file_editor insert` |
| Mechanical rewrite across many files | `sed -i` + `git diff` review |
| Multi-file patch from a diff | `git apply --check` then `git apply` |
| Patch from a mailing list | `git am` |
| Structured edit (JSON/YAML/AST) | `python3 - <<'PY'` |
| Whole generated file | heredoc `cat > file <<'EOF'` |

## 3. `file_editor` mechanics

```text
view        -> numbered lines, directories up to 2 levels
create      -> refuses existing paths
str_replace -> exactly one occurrence, including overlapping matches
insert      -> after line N
undo_edit   -> restores the previous version (last 5 per file)
```

Verified internals:

- Occurrence counting includes overlapping matches (`aa` occurs twice in `aaa`), so ambiguity is refused instead of silently replacing the first hit.
- If no verbatim match exists, `old_str` is stripped and retried. `new_str` is never stripped.
- Writes are atomic: temp file in the same directory, permission bits preserved, then `Path.replace`.
- Symlinks are resolved before writing, so the target is edited, not replaced by a regular file.
- CRLF files stay CRLF; a failed encoding conversion falls back to UTF-8 rather than truncating.
- Each edit records the previous content for `undo_edit`.

## 4. Anatomy of a strong anchor

Bad:

```text
old_str = "return result"
```

Good:

```text
old_str = """def compute_total(items):
    total = 0
    for item in items:
        total += item.price
    return result"""
```

Rules:

- Include 3-5 lines of context.
- Include the line you change plus a stable neighbor.
- Avoid anchors that appear in tests, docs, or duplicated helpers.
- Prefer the smallest block that is still unique.
- Do not include trailing whitespace you did not verify.

## 5. Worked patterns

### 5.1 Change one expression

1. `view` the function.
2. `str_replace` the expression with one surrounding line.
3. `view` the range.
4. Run the narrowest test.

```text
file_editor str_replace path=/workspace/project/src/pricing.py
  old_str="    if quantity > 0:\n        return price * quantity"
  new_str="    if quantity > 0:\n        return price * quantity * discount"
```

### 5.2 Add a config key

1. `view` the end of the mapping.
2. `str_replace` the last key plus its value.
3. Validate with the parser (`python -c "import json..."` or `yaml.safe_load`).

### 5.3 Rename a symbol across a repo

1. `grep -rn "\bold_name\b"` to size the change.
2. If it is mechanical and unique, `sed -i` per file.
3. `git diff` and `git diff --check`.
4. Run tests.

Do not use a broad regex when the symbol appears in strings, docs, or third-party code.

### 5.4 Apply a unified diff

```bash
git apply --check change.diff
git apply change.diff
git diff --check
```

If the diff was generated elsewhere and context drifted:

```bash
patch -p1 --dry-run < change.diff
patch -p1 < change.diff
```

### 5.5 Generate a whole file

```bash
cat > /workspace/project/config/new.yaml <<'EOF'
key: value
EOF
```

Read it back with `file_editor view` before relying on it.

## 6. Verification ladder

Use the cheapest check that can fail:

1. `file_editor view` the edited range.
2. `git diff --check` for whitespace errors.
3. Syntax/parse check (`python -m py_compile`, `node --check`, `jq`, `yaml.safe_load`).
4. Type check or lint on the touched file.
5. Narrow unit test.
6. Full test suite only when the change is broad.

If a check fails, fix forward with another `str_replace`; do not stack blind edits.

## 7. Rollback

| Scope | Command |
|---|---|
| Last edit to one file | `file_editor undo_edit` |
| One file to HEAD | `git checkout -- path` |
| All uncommitted changes | `git stash` (or `git restore .`) |
| Applied patch | `git apply -R change.diff` |
| Commit | `git revert <sha>` |

Before a risky multi-file change, create a checkpoint commit or `git stash create`.

## 8. Idempotency

- Check before insert: `grep -q "key:" file || sed -i ...`
- `git apply --check` fails cleanly if the patch is already applied.
- `file_editor create` refuses existing files, which prevents duplicate writes.
- For config merges, parse the file and set the key instead of appending.

## 9. Conflict handling

| Symptom | Cause | Fix |
|---|---|---|
| "Multiple occurrences" | anchor not unique | add context lines |
| "did not appear verbatim" | whitespace, tabs, CRLF, or stale content | `view` again; copy exact text |
| File changed under you | another process or agent edited it | re-read, re-anchor |
| Patch does not apply | context drift | regenerate the diff or use `patch` fuzz |
| File is binary | wrong file or encoding | use the right tool; do not force text |

Never bypass a uniqueness error with a broader replacement. Re-anchor.

## 10. `apply_patch` (when enabled)

The SDK ships an OpenAI GPT-5.1 style patch tool:

```text
*** Begin Patch
*** Update File: path/to/file.py
@@
-old line
+new line
*** End Patch
```

It resolves paths against the workspace root, rejects path escapes, reports `fuzz`, and returns a structured commit. It is useful for multi-file patches, but it is not part of the default runtime. If it is unavailable, use `git apply` or `file_editor`.

## 11. Anti-patterns

- Rewriting a whole file to change one line.
- Using `old_str` with only the changed line.
- Editing generated files instead of their source.
- Applying a patch without `--check`.
- Mixing formatting changes with logic changes.
- Leaving the workspace dirty before a long operation.
- Assuming a successful write means a correct program; run a check.
