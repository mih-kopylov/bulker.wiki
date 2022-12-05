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
  -n, --name strings   Names of the repositories to remove from the group
      --pipe           Read from stdin after a pipe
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

* [bulker groups](bulker_groups.md)	 - Manages repositories groups

