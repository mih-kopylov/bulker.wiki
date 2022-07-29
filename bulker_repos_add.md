## bulker repos add

Adds a new repository to the supported list

```
bulker repos add [flags]
```

### Options

```
  -h, --help           help for add
      --name string    Name of the repository
      --tags strings   Tags of the repository
      --url string     URL of the repository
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

