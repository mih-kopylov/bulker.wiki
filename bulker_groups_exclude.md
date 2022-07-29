## bulker groups exclude

Removes repositories from an existing group

### Synopsis

Updates the configured group content with adding new repositories.
If the repo to be removed does not exist in the group, it will be ignored.

```
bulker groups exclude [flags]
```

### Options

```
  -g, --group string   Name of the group to update
  -h, --help           help for exclude
      --pipe           Read from stdin after pipe
  -r, --repo strings   Repositories to remove from the group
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

