## bulker repos

Configures repositories that bulker works with

### Options

```
  -h, --help   help for repos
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
* [bulker repos add](bulker_repos_add.md)	 - Adds a new repository to the supported list
* [bulker repos export](bulker_repos_export.md)	 - Exports the repositories configuration into an external git repository
* [bulker repos import](bulker_repos_import.md)	 - Imports the repositories configuration from an external git repository
* [bulker repos list](bulker_repos_list.md)	 - Prints a list of supported repositories
* [bulker repos remove](bulker_repos_remove.md)	 - Remove one repo from the supported list

