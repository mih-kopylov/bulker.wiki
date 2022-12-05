## bulker git push

Push branches to remote

### Synopsis

Push branches to remote.
If -b <branchName> is defined, pushes the only branch. Otherwise pushes all branches

```
bulker git push [flags]
```

### Options

```
  -a, --all             Push all branches if defined
  -b, --branch string   Name of the branch to push
  -f, --force           Use force push if defined
  -g, --group strings   Groups of the repositories to process
  -h, --help            help for push
  -n, --name strings    Names of the repositories to process. Can be regexp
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

* [bulker git](bulker_git.md)	 - Runs git operations on the repositories

