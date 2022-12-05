## bulker groups create

Creates a new group with provided content

```
bulker groups create [flags]
```

### Options

```
  -f, --force          Recreate the group if a group with such a name already exists
      --from string    Name of the group to use as a source for the new one. 
                       Use 'previous' to refer to the previous command result
  -g, --group string   Name of the group to remove
  -h, --help           help for create
  -n, --name strings   Names of the repositories to add to the group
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

