## bulker git clone

Clones the configured repositories out if they have not been yet

```
bulker git clone [flags]
```

### Options

```
  -g, --group strings      Groups of the repositories to process
  -h, --help               help for clone
  -n, --name strings       Names of the repositories to process. Can be regexp
      --recreate           Delete the repository directory and start clone from scratch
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

* [bulker git](bulker_git.md)	 - Runs git operations on the repositories

