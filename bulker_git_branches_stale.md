## bulker git branches stale

Prints a list of stale repository branches

### Synopsis

Prints a list of repository branches that are not merged to reference branch and have commits older
than specified age.

```
bulker git branches stale [flags]
```

### Options

```
  -a, --age string      Minimal age of the last commit in branches to consider them stale
  -g, --group strings   Groups of the repositories to process
  -h, --help            help for stale
  -m, --mode GitMode    Git work mode. Whether to process local repository or remote or both. Available types are: all, local, remote (default local)
  -n, --name strings    Names of the repositories to process. Can be regexp
  -r, --ref string      Git reference to compare branches with. If not set, the default repository branch is set
  -t, --tag strings     Tags of the repositories to process
```

### Options inherited from parent commands

```
      --debug                    Enable debug level logging. Hide progress bar as well.
      --max-workers string       Maximum number of workers to process repositories simultaneously (default "10")
      --no-progress              Do not show progress bar during repositories processing
      --output OutputFormat      Set commands output format. Available formats: log, line, json, table (default table)
      --repos-directory string   Root directory for all the repositories to store (default ".")
      --run-mode RunMode         Parallel (par) or sequential (seq) run mode for repositories processing (default par)
      --settings string          Settings file name, where list of repositories and other user data is stored (default "/home/runner/.bulker/settings.yaml")
```

### SEE ALSO

* [bulker git branches](bulker_git_branches.md)	 - Manages git branches

