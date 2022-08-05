## bulker status

Prints status of all registered repositories

### Synopsis

Prints status of all registered repositories. Status value can be one of:
* Clean - the repository successfully cloned, there are no uncommitted changes
* Dirty - the repository successfully cloned, but there are uncommitted changes
* Missing - the repository is not cloned yet

```
bulker status [flags]
```

### Options

```
  -g, --group strings         Groups of the repositories to process
  -h, --help                  help for status
  -n, --name strings          Names of the repositories to process. Can be regexp
      --ref RefFilter         Keep repositories with specified ref.
                              Examples: 
                              "bulker status --ref master" - will keep only repositories with "master" ref
                              "bulker status --ref !master" - will keep repositories with any ref except "master"
      --status StatusFilter   Keep repositories with specified status.
                              Examples: 
                              "bulker status --status clean" - will keep only repositories with "Clean" status
                              "bulker status --status !clean" - will keep repositories with any status except "Clean"
  -t, --tag strings           Tags of the repositories to process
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

* [bulker](bulker.md)	 - Runs different operations on a bunch of repositories in bulk mode

