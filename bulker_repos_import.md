## bulker repos import

Imports the repositories configuration from an external git repository

```
bulker repos import [flags]
```

### Options

```
  -h, --help            help for import
  -r, --remote string   URL of the remote repository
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

* [bulker repos](bulker_repos.md)	 - Configures repositories that bulker works with

