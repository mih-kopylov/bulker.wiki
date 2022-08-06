## bulker git commit

Commit changes

```
bulker git commit [flags]
```

### Options

```
  -g, --group strings    Groups of the repositories to process
  -h, --help             help for commit
  -m, --message string   Commit message
  -n, --name strings     Names of the repositories to process. Can be regexp
  -p, --pattern string   File pattern to commit.
                         See https://git-scm.com/docs/gitglossary#Documentation/gitglossary.txt-glob for documentation.
                         If missed, all added/changed/removed files will be committed.' (default "**")
  -t, --tag strings      Tags of the repositories to process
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

* [bulker git](bulker_git.md)	 - Runs git operations on the repositories

