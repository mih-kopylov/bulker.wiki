## bulker files rename

Rename source file into target

```
bulker files rename [flags]
```

### Options

```
  -f, --force           Force renaming if target file already exists, rewriting the target file
  -g, --group strings   Groups of the repositories to process
  -h, --help            help for rename
  -n, --name strings    Names of the repositories to process. Can be regexp
      --source string   File name to rename. The path is considered relative to the repository root.
                        The following examples are equal:
                        - README.md
                        - ./README.md
                        - /README.md
  -t, --tag strings     Tags of the repositories to process
      --target string   File name to rename to. The same rules as for "source" flag are applied
```

### Options inherited from parent commands

```
      --debug                    Enable debug level logging. Hide progress bar as well.
      --max-workers string       Maximum number of workers to process repositories simultaneously (default "10")
      --no-progress              Do not show progress bar during repositories processing
      --output string            Set commands output format. Available formats: log, line, json, table (default "table")
      --repos-directory string   Root directory for all the repositories to store (default ".")
      --run-mode RunMode         Parallel (par) or sequential (seq) run mode for repositories processing (default par)
      --settings string          Settings file name, where list of repositories and other user data is stored (default "/home/runner/.bulker/settings.yaml")
```

### SEE ALSO

* [bulker files](bulker_files.md)	 - Manages files in the repositories

