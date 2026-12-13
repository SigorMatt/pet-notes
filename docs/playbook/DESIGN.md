# Design

Owned by the architect. Records what is being built and why; the playbook says in what order.

## Goals

- A small command-line notes tool: add, list, search, tag and export notes.
- Python standard library only, at run time and in the tests.
- Notes live in one human-readable JSON file that the tool never corrupts.
- Every behaviour below is covered by tests that run with one command.
- GitHub Actions runs those tests on every push and pull request.

## Non-goals

- Editing or deleting notes, and removing tags.
- Multi-line notes.
- Packaging, an installer or a PyPI release: no `pyproject.toml`, `setup.py` or requirements files.
- Concurrent writers: no file locking.
- Regular expressions, wildcards or multi-term queries in search.
- Export formats other than Markdown, and filtered exports.
- Colour, paging, interactive prompts, configuration files.

## Architecture

One Python package, `petnotes/`, run as `python3 -m petnotes`. It runs wherever Python 3.11 or later runs; nothing is installed and nothing talks to the network.

| Module | Role |
| --- | --- |
| `petnotes/__main__.py` | Calls `cli.main()` and exits with its return value |
| `petnotes/cli.py` | `main(argv=None) -> int`: argument parsing (`argparse`), validation, output lines, exit codes |
| `petnotes/store.py` | Loading, validating and atomically saving the JSON store; adding notes, adding tags, filtering |
| `petnotes/export.py` | Rendering notes as Markdown |

`cli.py` is the only module that prints or exits. `store.py` and `export.py` raise exceptions; `cli.py` turns them into a message and an exit code. Tests live in `tests/` and use `unittest`. They call `cli.main([...])` with a temporary store file; at least one test runs the tool as a subprocess.

## Interfaces

### Command line

```text
python3 -m petnotes [--file PATH] <command> [arguments]
```

The program name in usage and error messages is `pet-notes`. `--file` comes before the command.

| Command | Does | Prints on success (stdout) | Since |
| --- | --- | --- | --- |
| `add TEXT` | Adds a note | `Added note <id>` | P1-1 |
| `list` | Lists every note | One note line per note, ascending ID | P1-1 |
| `search QUERY` | Lists the notes whose text matches `QUERY` | One note line per match, ascending ID | P1-2 |
| `add TEXT -t TAG`, `--tag TAG` | Adds a note with tags; the option repeats | `Added note <id>` | P1-3 |
| `tag ID TAG [TAG ...]` | Adds tags to an existing note | `Tagged note <id>: #<tag> #<tag>` (the note's whole tag set) | P1-3 |
| `list --tag TAG` | Lists the notes that have `TAG` | One note line per note, ascending ID | P1-3 |
| `export PATH` | Writes every note to a Markdown file | `Exported <n> notes to <PATH>` (`1 note` for one) | P1-4 |

**Note line:** `<id>: <text>`. A note with tags gets two spaces and its tags, sorted, each with a `#`: `3: Buy cat food  #cat #food`.

**Nothing to show** (an empty or missing store, no match, an unused tag): print nothing, exit 0.

**Store path,** first that applies: the `--file` option; the `PET_NOTES_FILE` environment variable, if set and not empty; `~/.pet-notes.json`.

**Note text:** leading and trailing whitespace is stripped. Empty text, or text containing a line break, is a usage error.

**Tags:** lowercased before anything else. A valid tag is 1 to 32 characters from `a-z`, `0-9`, `_` and `-`. Anything else is a usage error. Adding a tag a note already has changes nothing and is not an error. `list --tag` lowercases its argument and matches the whole tag.

**Search:** `QUERY` is one literal string, never a pattern, and is compared with note text only, never with tags. An empty or whitespace-only query is a usage error. How it matches (letter case, whole words or parts of words) is open: see Q-1.

**Exit codes and errors:**

| Code | When | Output |
| --- | --- | --- |
| 0 | Success, including nothing to show | stdout only |
| 1 | The store can't be read, isn't valid, or can't be written; `tag` names an ID that doesn't exist; the export file can't be written | One line on stderr starting `pet-notes: error: ` |
| 2 | Usage error: unknown command or option, missing argument, a non-integer `ID`, invalid text, tag or query, `export` onto the store file | `argparse`'s usage, then a line on stderr starting `pet-notes: error: ` |

A command that fails changes no file.

### Export format

UTF-8, `\n` line endings, one trailing newline. A heading, a blank line, then one list item per note in ascending ID:

```markdown
# Notes

- **1** (2026-12-13) Buy cat food `#cat` `#food`
- **2** (2026-12-14) Call the vet
```

- The date is the date part of `created` (UTC).
- In the text, each of these characters gets a backslash before it: `\`, `` ` ``, `*`, `_`, `[`, `]`, `<`, `>`, `&`.
- Tags follow the text, sorted, each as a code span with a `#`. A note without tags has none.
- With no notes the file is exactly `# Notes` and a newline.
- An existing file at `PATH` is replaced. The write is atomic, like the store's. A missing parent directory is an error (exit 1).
- If `PATH` is the store file itself, the command refuses (exit 2).

## Data

One JSON file, the store. It lasts until the user deletes it.

```json
{
  "version": 1,
  "notes": [
    {"id": 1, "text": "Buy cat food", "created": "2026-12-13T06:00:00Z", "tags": ["cat", "food"]}
  ]
}
```

- `version`: always `1`. Any other value is a store error (exit 1).
- `id`: an integer. A new note gets the highest existing ID plus one, or 1 in an empty store.
- `text`: one line, as described under Note text.
- `created`: the UTC time the note was added, `YYYY-MM-DDTHH:MM:SSZ`.
- `tags`: a list of valid tags, unique and sorted. Present from P1-1 on, as `[]` until P1-3.
- The file is UTF-8, indented by two spaces, with non-ASCII characters written as themselves and one trailing newline.
- **Loading:** a missing file is an empty store. A file that isn't JSON, or doesn't have this shape (types included), is a store error; the file is left untouched. Keys this schema doesn't name are dropped at the next write.
- **Saving:** write a temporary file in the store's directory, then `os.replace` it over the store. A missing parent directory is an error (exit 1); the tool creates no directories.

## Open questions

Not decided, on purpose. Each is Matthew's decision; none is the lead's discretion. A decision is recorded as a `D-n` below.

### Q-1: How search matches text

Two things are open for `search`:

- **Letter case:** whether `cat` finds a note saying `Cat`.
- **Whole words:** whether `cat` finds a note saying `category`.

Everything else about search is settled above (D-8).

## Decision log

### D-1: Standard library only, Python 3.11 or later, `unittest`

- **Date:** 2026-12-13
- **Decision:** The package and its tests import only the standard library. The minimum Python is 3.11. Tests use `unittest` and run with `python3 -m unittest discover -s tests -t . -v`.
- **Rationale:** Matthew's brief. 3.11 is the oldest version still supported upstream; the cloud machines run 3.13.
- **Rejected alternatives:** pytest (a dependency); Python 3.10 (end of life).

### D-2: Run as a module, no packaging

- **Date:** 2026-12-13
- **Decision:** The tool runs as `python3 -m petnotes` from a checkout. No `pyproject.toml`, entry-point script or installer.
- **Rationale:** Keeps the project to code and tests. Packaging files are on the merge-hold list.
- **Rejected alternatives:** a `pet-notes` console script through `pyproject.toml` (packaging for no v1 gain).

### D-3: Store path: `--file`, then `PET_NOTES_FILE`, then `~/.pet-notes.json`

- **Date:** 2026-12-13
- **Decision:** As under Interfaces, Store path.
- **Rationale:** Tests and scripts need an explicit path; daily use needs none.
- **Rejected alternatives:** a store in the current directory (notes scatter); XDG directories (more rules than the tool is worth).

### D-4: One JSON file, schema version 1, tags in the schema from the start

- **Date:** 2026-12-13
- **Decision:** As under Data. Integer IDs, highest plus one. `tags` is written from P1-1 on.
- **Rationale:** Matthew's brief names JSON. Writing `tags` early means P1-3 changes no file format.
- **Rejected alternatives:** SQLite (not the brief); UUIDs (awkward to type in `tag ID`); adding `tags` in P1-3 (a format change mid-project).

### D-5: Atomic writes, no locking

- **Date:** 2026-12-13
- **Decision:** Every write goes to a temporary file in the same directory, then `os.replace`. No lock file. The tool creates no directories.
- **Rationale:** A crash or a failed command can't leave half a store. One user, one process is the expected use.
- **Rejected alternatives:** writing in place (can truncate the store); file locking (differs per platform, out of scope).

### D-6: Single-line notes that are only added

- **Date:** 2026-12-13
- **Decision:** Note text is one line. v1 has no edit, delete or untag.
- **Rationale:** Keeps list, search and export line-oriented, and the five items small.
- **Rejected alternatives:** multi-line text (needs display and export rules); delete (needs ID-reuse rules).

### D-7: Tags are lowercase, from a small character set

- **Date:** 2026-12-13
- **Decision:** As under Interfaces, Tags.
- **Rationale:** `Cat` and `cat` as two tags would surprise. The character set keeps tags safe in note lines and in Markdown code spans.
- **Rejected alternatives:** free-text tags (need escaping everywhere); case-sensitive tags.

### D-8: Search takes one literal query and reads note text only

- **Date:** 2026-12-13
- **Decision:** As under Interfaces, Search. No match prints nothing and exits 0. Letter case and whole-word matching are left open as Q-1.
- **Rationale:** Tags have `list --tag`. Exit 0 on no match keeps scripts simple and matches `list`.
- **Rejected alternatives:** regular expressions (non-goal); exit 1 on no match, as `grep` does (an error code for a normal result).

### D-9: Markdown export as one list, replacing the target

- **Date:** 2026-12-13
- **Decision:** As under Export format.
- **Rationale:** One line per note is easy to read and to test against a golden file. Replacing the target is what an output path usually means; refusing the store path prevents the one destructive mistake.
- **Rejected alternatives:** a heading per note (long); refusing to overwrite without `--force` (an option for little gain); no escaping (a note with `*` or `<` would change the document).

### D-10: Exit codes 0, 1 and 2, errors on stderr

- **Date:** 2026-12-13
- **Decision:** As under Exit codes and errors. Validation errors go through `argparse`'s own error path.
- **Rationale:** Matches `argparse`'s behaviour for usage errors, and separates "you called it wrong" from "it couldn't do it".
- **Rejected alternatives:** one error code for everything.

### D-11: CI is one workflow that runs the test command

- **Date:** 2026-12-13
- **Decision:** `.github/workflows/tests.yml` runs on `push` and `pull_request` for every branch: one job on `ubuntu-latest`, a matrix of Python 3.11 and 3.13, running the playbook's test command. It has `permissions: contents: read` and uses no secrets. Workflow files stay on the merge-hold list, so Matthew approves that merge.
- **Rationale:** Matthew's brief. The matrix covers the minimum version and the one the leads test on.
- **Rejected alternatives:** a wider matrix or other operating systems (slower, nothing here is platform-specific); linting or coverage jobs (not asked for).
