# `todoon`

## Usage

```bash
'''

  Checks files for occurrences of TODO or FIXME and reports them for use with
  automation or other development operations.

'''

Arguments:
  [FILES]...  If specified, only these [FILES] will be scanned for TODOs and
              FIXMEs. Otherwise, all files in the current working directory
              except for those specified in .todo-ignore will be scanned.

Options:
  -p, --print / -i, --issue  Whether to print the discovered TODOs and FIXMEs
                             to stderr or to try an generate GitHub issues
                             [default: print]
  -s, --silent               If specified, todoon will not exit with an error
                             code even when TODOs and/or FIXMEs are detected
  -f, --force                If specified, the .todo-ignore file will not be
                             used. NOT RECOMMENDED
  -v, --verbose              If specified, todoon will not to print lengthy or
                             numerous messages (like each encoding failure)
  --help                     Show this message and exit. 
```

### Arguments

[FILES]
: This optional argument allows you to specify which files todoon should scan. When left blank, todoon will scan every
file in the working directory that is not filtered out by the .todo-ignore

### Options

--mode PRINT
: The default configuration, will print the discovered issues to stderr

--mode ISSUE
: Will generate issues and submit them via the [gh cli](https://cli.github.com/), with checks (see [Issues](#issues))

--silent
: Do not exit with a non-zero exit code, even if TODOs and/or FIXMEs are found

--force
: Run todo_check without a .todo-ignore. NOT RECOMMENDED! There could be a lot of files in there.

--verbose
: Print everything while running todoon, this will print each encoding error and which file it concerns.

--ni FILENAME
: Copy the contents of other files into a **N**EW [.todo-ignore](#todo-ignore), this option must be specified for each.
e.g. `--ni .gitignore --ni .prettierignore`

--xi FILENAME
: Copy the contents of other files into a E**X**ISTING [.todo-ignore](#todo-ignore), this option must be specified for
each. e.g. `--ni .gitignore --xi .prettierignore`

If a file discovered by `todoon` is not of a supported
encoding [see [SUPPORTED_ENCODINGS_TODO_CHECK](todo_or_not/localize.py) for most up-to-date list] it will be skipped.
The number of skipped files is summarized at the end of the run.

### Feedback

todoon will summarize the run in stderr when it completes, it will also update a number of environment variables during
and after the run:

- `$TODOON_STATUS`
    - `starting`
    - `parsing-todo-ignore` (if applicable)
    - `collecting-targets` (if no targets specified)
    - `collecting-issues` (if mode is "issue")
    - `scanning-files`
- `$TODOON_PROGRESS`
    - starting at status `scanning-files`, this variable is updated to a percentage (e.g. '18.7') which reflects the
      number of targets scanned of all targets found
- `$TODOON_FILES_SCANNED`
- `$TODOON_TODOS_FOUND`
- `$TODOON_FIXMES_FOUND`
- `$TODOON_ENCODING_ERRORS`
- `$TODOON_ISSUES_GENERATED`
- `$TODOON_DUPLICATE_ISSUES_AVOIDED`



### Issues

Issues are generated up to a limit (see [Environment Variables](Settings#environment-variables)) and contain the line which contains the TODO or FIXME and up to `$MAXIMUM_ISSUES_GENERATED` of the preceding and following lines. See [the examples in the README](https://github.com/Start-Out/todo-or-not?tab=readme-ov-file#example) for a good representation of how these look.

Issue generation is best supported from GitHub actions, the YAML included in this repository generates the necessary credentials and keeps them safe for you, so it's the most recommended option. However, if you wish to run this elsewhere, you must supply valid values to each of the following environment variables:

- GITHUB_REF_NAME
- GITHUB_REPOSITORY
- GITHUB_TRIGGERING_ACTOR

### Examples

> Find ALL issues in the current working directory (including any hidden folders/files) and exit non-zero if any are
> found
>
> ```bash
> todoon --force
> ```

> Show the issues the files "a.txt", "b.txt", and all the files that are under the directory "c/" without failing
>
> ```bash
> todoon --silent a.txt b.txt c/
> ```

> Generate all the issues found in the project that haven't already been generated (
> assumes [issues environment](#issues) is set up correctly and a .todo-ignore is in place)
>
> ```bash
> gh auth login 
> todoon --silent --mode issue 
> ```
