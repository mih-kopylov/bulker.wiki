## bulker configure

Configures bulker and saves the configuration to file for future calls

```
bulker configure [flags]
```

### Options

```
  -h, --help           help for configure
  -m, --mode GitMode   Git work mode. Whether to process local repository or remote or both. Available types are: all, local, remote (default local)
  -s, --save string     (default "/home/runner/.bulker/bulker.yaml")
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

* [bulker](bulker.md)	 - Runs different operations on a bunch of repositories in bulk mode

