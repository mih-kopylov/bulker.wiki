## bulker repos list

Prints a list of supported repositories

```
bulker repos list [flags]
```

### Options

```
  -h, --help               help for list
  -n, --name strings       Names of the repositories to process
      --run-mode RunMode   Parallel (par) or sequential (seq) run mode for repositories processing (default par)
  -t, --tag strings        Tags of the repositories to process
```

### Options inherited from parent commands

```
      --debug             Enable debug level logging
      --output string     Set commands output format. Available formats: log, line, json (default "log")
      --settings string   Settings file name, where list of repositories is stored (default "/home/runner/.bulker/settings.yaml")
```

### SEE ALSO

* [bulker repos](bulker_repos.md)	 - Configures repositories that bulker works with

