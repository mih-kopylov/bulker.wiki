## bulker git branches list

Prints a list of repository branches

### Synopsis

Prints a list of repository branches.
If a repository doesn't have any branch matching pattern, the repository will be omitted in the result

```
bulker git branches list [flags]
```

### Options

```
  -g, --group strings    Groups of the repositories to process
  -h, --help             help for list
  -m, --mode GitMode     Git work mode. Whether to process local repository or remote or both. Available types are: all, local, remote (default local)
  -n, --name strings     Names of the repositories to process. Can be regexp
  -p, --pattern string   Regexp pattern of the branches to show (default ".*")
  -t, --tag strings      Tags of the repositories to process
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

