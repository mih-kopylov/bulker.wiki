## bulker status

Prints status of all registered repositories

### Synopsis

Prints status of all registered repositories. Status value can be one of:
* OK - the repository successfully cloned, there are no uncommitted changes
* DIRTY - the repository successfully cloned, but there are uncommitted changes
* MISSING - the repository is not cloned yet

```
bulker status [flags]
```

### Options

```
      --dirty              Keep repositories with 'DIRTY' status
  -g, --group strings      Groups of the repositories to process
  -h, --help               help for status
      --missing            Keep repositories with 'MISSING' status
  -n, --name strings       Names of the repositories to process. Can be regexp
      --ok                 Keep repositories with 'OK' status
      --run-mode RunMode   Parallel (par) or sequential (seq) run mode for repositories processing (default par)
  -t, --tag strings        Tags of the repositories to process
```

### Options inherited from parent commands

```
      --debug                Enable debug level logging
      --max-workers string   Maximum number of workers to process repositories simultaneously (default "10")
      --no-progress          Do not show progress bar during repositories processing
      --output string        Set commands output format. Available formats: log, line, json, table (default "line")
      --settings string      Settings file name, where list of repositories is stored (default "/home/runner/.bulker/settings.yaml")
```

### SEE ALSO

* [bulker](bulker.md)	 - Runs different operations on a bunch of repositories in bulk mode

