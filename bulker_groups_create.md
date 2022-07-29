## bulker groups create

Creates a new group with provided content

```
bulker groups create [flags]
```

### Options

```
  -f, --force          Recreate the group if a group with such a name already exists
  -g, --group string   Name of the group to remove
  -h, --help           help for create
      --pipe           Read from stdin after pipe
  -r, --repo strings   Repositories to add to the group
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

* [bulker groups](bulker_groups.md)	 - Manages repositories groups

