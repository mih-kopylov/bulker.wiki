## bulker groups

Manages repositories groups

### Options

```
  -h, --help   help for groups
```

### Options inherited from parent commands

```
      --debug                    Enable debug level logging. Hide progress bar as well.
      --max-workers string       Maximum number of workers to process repositories simultaneously (default "10")
      --no-progress              Do not show progress bar during repositories processing
      --output string            Set commands output format. Available formats: log, line, json, table (default "table")
      --repos-directory string   Root directory for all the repositories to store (default ".")
      --run-mode RunMode         Parallel (par) or sequential (seq) run mode for repositories processing (default par)
      --settings string          Settings file name, where list of repositories and other user data is stored (default "/home/runner/.bulker/settings.yaml")
```

### SEE ALSO

* [bulker](bulker.md)	 - Runs different operations on a bunch of repositories in bulk mode
* [bulker groups append](bulker_groups_append.md)	 - Adds repositories to an existing group
* [bulker groups clean](bulker_groups_clean.md)	 - Removes all configured groups
* [bulker groups create](bulker_groups_create.md)	 - Creates a new group with provided content
* [bulker groups exclude](bulker_groups_exclude.md)	 - Removes repositories from an existing group
* [bulker groups get](bulker_groups_get.md)	 - Prints repositories of the provided group
* [bulker groups list](bulker_groups_list.md)	 - Prints a list of configured groups
* [bulker groups remove](bulker_groups_remove.md)	 - Removes a group

