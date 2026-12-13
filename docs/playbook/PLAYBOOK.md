# Playbook

pipeline: main
repo: SigorMatt/pet-notes
room: 1
test: python3 -m unittest discover -s tests -t . -v

Owned by the architect; the lead reads it and acts on it. Every item has testable acceptance criteria that a cloud machine can check (4 CPUs, 16 GB, no GPU, internet only through the allowlist). Anything else is marked as a manual check for Matthew.

## Phases

### Phase 1: pet-notes v1

Goal: a tested command-line notes tool with add, list, search, tags and Markdown export, and CI that runs its tests. Items: P1-1, P1-2, P1-3, P1-4, P1-5. Mission budget: 8 hours.

Missions: exactly one mission per item, in item order, P1-1 first and P1-5 last. This is Matthew's instruction, not the lead's discretion.

## Items with criteria

Formats, messages and exit codes are in `DESIGN.md`, Interfaces and Data. In the checks, `F` is a store file in a temporary directory.

### P1-1: Add and list notes, stored in a JSON file

- [ ] `add "Buy cat food"` with `--file F`, where `F` doesn't exist, creates `F`, prints `Added note 1` and exits 0; a second `add` prints `Added note 2`. Check: `tests/test_add_list.py`.
- [ ] After those adds, `F` parses as JSON with the shape under Data: `version` 1, and per note an integer `id`, the `text`, a `created` time in the `YYYY-MM-DDTHH:MM:SSZ` form, and `tags` equal to `[]`. A note with non-ASCII text is stored as those characters, not as `\u` escapes. Check: the test reads `F` as bytes and with `json.load`.
- [ ] `list` prints one `<id>: <text>` line per note in ascending ID. On a missing store, and on a store with no notes, it prints nothing and exits 0. Check: `tests/test_add_list.py`.
- [ ] The store path is `--file`, else `PET_NOTES_FILE`, else `~/.pet-notes.json`. Check: a test with `PET_NOTES_FILE` set, one with `--file` overriding it, and one with `HOME` pointing at a temporary directory.
- [ ] Empty text, whitespace-only text and text with a line break exit 2. A store that isn't JSON, has another `version`, or has the wrong shape exits 1, as does a store path whose directory doesn't exist. Each prints a stderr line starting `pet-notes: error: ` and leaves `F` byte-for-byte unchanged. Check: `tests/test_errors.py`.
- [ ] Saving is atomic: a test makes `os.replace` raise during `add`, then finds `F` unchanged and no temporary file left in its directory.
- [ ] At least one test runs `python -m petnotes` as a subprocess (`sys.executable`) and checks its output and exit code.
- [ ] Standard library only: a test parses every `petnotes/*.py` with `ast` and fails on an import that is neither in `sys.stdlib_module_names` nor `petnotes` itself.
- [ ] `README.md` shows how to run the tool and the tests, and documents `add`, `list` and the store path. Check: read it.
- [ ] The test command passes on the mission branch.

### P1-2: Search notes by text

- [ ] `search QUERY` prints the matching notes as note lines in ascending ID. Check: `tests/test_search.py`, with a query that is a whole word of one note in the same letter case, so it matches whatever Q-1 decides.
- [ ] A query that occurs in no note prints nothing and exits 0. Check: `tests/test_search.py`.
- [ ] The query is literal: `a.c` doesn't find a note whose text is `abc`. Check: `tests/test_search.py`.
- [ ] Only note text is searched: a note whose tags contain the query but whose text doesn't isn't found. Check: the test writes `F` directly with a tagged note.
- [ ] An empty or whitespace-only query exits 2 with a stderr line starting `pet-notes: error: `. Check: `tests/test_search.py`.
- [ ] Letter case and whole-word matching behave as the decision on Q-1 in `DESIGN.md` says, with at least one test for each: a query that differs from the note only in letter case, and a query that is part of a longer word. Q-1 is open (`DESIGN.md`, Open questions): this criterion can't be met until Matthew decides it.
- [ ] `README.md` documents `search` and how it matches. Check: read it.
- [ ] The test command passes on the mission branch.

### P1-3: Tag notes and list by tag

- [ ] `add TEXT -t TAG`, with `-t` or `--tag` given once or several times, stores the note with those tags. Check: `tests/test_tags.py` reads `F`.
- [ ] `tag ID TAG [TAG ...]` adds the tags to note `ID` and prints `Tagged note <id>: ` followed by the note's whole tag set, sorted, each with a `#`. Adding a tag the note already has changes nothing and exits 0. Check: `tests/test_tags.py`.
- [ ] Tags are lowercased, and stored unique and sorted: `-t Food -t cat -t food` stores `["cat", "food"]`. Check: `tests/test_tags.py` reads `F`.
- [ ] An invalid tag (empty, longer than 32 characters, or with a character outside `a-z`, `0-9`, `_`, `-` after lowercasing) exits 2, in `add` and in `tag`. A non-integer `ID` exits 2. An `ID` that doesn't exist exits 1. Each prints a stderr line starting `pet-notes: error: ` and leaves `F` unchanged. Check: `tests/test_tags.py`.
- [ ] `list --tag TAG` prints only the notes that have the tag, and treats `--tag Cat` as `cat`. A tag no note has prints nothing and exits 0. Check: `tests/test_tags.py`.
- [ ] `list`, `list --tag` and `search` show a tagged note as `<id>: <text>  #<tag> #<tag>`, and an untagged note as before. Check: `tests/test_tags.py`.
- [ ] A store written before this mission (every `tags` is `[]`) loads and lists unchanged. Check: a test with such a file.
- [ ] `README.md` documents `-t`, `tag` and `list --tag`, and the tag rules. Check: read it.
- [ ] The test command passes on the mission branch.

### P1-4: Export notes to a Markdown file

- [ ] `export PATH` writes the file described under Export format, prints `Exported <n> notes to <PATH>` (`1 note` for one) and exits 0. Check: `tests/test_export.py` compares the whole file with an expected string, for a store written directly with fixed `created` values, tagged and untagged notes.
- [ ] Each of `\`, `` ` ``, `*`, `_`, `[`, `]`, `<`, `>`, `&` in note text is written with a backslash before it. Check: a test with a note containing all nine.
- [ ] With no notes, and with a missing store, the file is exactly `# Notes` and a newline, and the message says `0 notes`. Check: `tests/test_export.py`.
- [ ] An existing file at `PATH` is replaced. The write is atomic: a test makes `os.replace` raise, then finds the old file unchanged and no temporary file left.
- [ ] A `PATH` whose directory doesn't exist exits 1. A `PATH` that is the store file exits 2 and leaves the store unchanged. Each prints a stderr line starting `pet-notes: error: `. Check: `tests/test_export.py`.
- [ ] `README.md` documents `export` with a sample of its output. Check: read it.
- [ ] The test command passes on the mission branch.

### P1-5: GitHub Actions runs the tests on every push and pull request

- [ ] `.github/workflows/tests.yml` exists and is the only workflow. It triggers on `push` and on `pull_request` with no branch filter, and has one job on `ubuntu-latest` with a matrix of Python 3.11 and 3.13 that checks out the code, sets up Python and runs the playbook's test command. Check: read the file.
- [ ] The workflow sets `permissions: contents: read`, and uses no secrets and no action other than `actions/checkout` and `actions/setup-python`. Check: read the file.
- [ ] On the mission's PR, the workflow's runs for the head commit finish with success for both Python versions. Check: `gh pr checks <PR> --repo SigorMatt/pet-notes`, and the gate's checks step.
- [ ] `README.md` says that CI runs the tests on every push and pull request. Check: read it.
- [ ] The run on `main` after the merge is green in the repo's Actions tab (manual check for Matthew).

This PR touches the merge-hold list, so the lead posts a `MERGE-HOLD` and Matthew approves the merge. That is expected.

## Merge-hold list

A PR touching any of these areas is held for Matthew (`MERGE-HOLD-n`). `*` stays within one path segment, `**/` matches any number of directories, including none, and matching ignores case.

- CI and workflow files: `.github/workflows/**`, `.github/actions/**`
- New dependencies or packaging: `**/requirements*.txt`, `**/requirements/*.txt`, `**/pyproject.toml`, `**/setup.py`,
  `**/setup.cfg`, `**/Pipfile`, `**/*.lock`
- Secrets and keys: `**/.env*`, `**/*.key`, `**/*.pem`
- Deleted or weakened tests: `tests/**`, `**/test_*`, `**/*_test.*`, `**/conftest.py`

## Environment needs

- Domains to allow: none
- Secrets to add: none
- Pushing `.github/workflows/tests.yml` (P1-5) needs a GitHub connection that may write workflow files. Matthew confirmed on 2026-12-13 that the Claude GitHub app has read and write access to workflows on all repositories. If the push is refused all the same, the lead escalates; only Matthew can fix it.

## Lead's discretion

- Names and structure inside the four modules, and private helpers.
- Test names and layout beyond the test files the criteria name; extra tests.
- The wording of error messages after the `pet-notes: error: ` prefix, and of `--help` text.
- The wording and layout of `README.md`.
- In the workflow: its name, the job and step names, and which current major versions of `actions/checkout` and `actions/setup-python` to use.

Not the lead's discretion: anything under Open questions in `DESIGN.md`; the commands, options, output lines, exit codes and file formats in `DESIGN.md`; any dependency; the order and number of missions.

## Phase 0 known debt

None.
