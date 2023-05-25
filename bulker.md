## bulker

Runs different operations on a bunch of repositories in bulk mode

### Options

```
      --debug                    Enable debug level logging. Hide progress bar as well.
  -h, --help                     help for bulker
      --max-workers string       Maximum number of workers to process repositories simultaneously (default "10")
      --no-progress              Do not show progress bar during repositories processing
      --output OutputFormat      Set commands output format. Available formats: log, line, json, table (default table)
      --repos-directory string   Root directory for all the repositories to store (default ".")
      --run-mode RunMode         Parallel (par) or sequential (seq) run mode for repositories processing (default par)
      --settings string          Settings file name, where list of repositories and other user data is stored (default "/home/runner/.bulker/settings.yaml")
```

### SEE ALSO

* [bulker configure](bulker_configure.md)	 - Configures bulker and saves the configuration to file for future calls
* [bulker files](bulker_files.md)	 - Manages files in the repositories
* [bulker git](bulker_git.md)	 - Runs git operations on the repositories
* [bulker groups](bulker_groups.md)	 - Manages repositories groups
* [bulker open](bulker_open.md)	 - Opens repository page in a browser
* [bulker properties](bulker_properties.md)	 - Manages configuration properties in different file formats
* [bulker repos](bulker_repos.md)	 - Configures repositories that bulker works with
* [bulker run](bulker_run.md)	 - Runs a custom command against each repository
* [bulker status](bulker_status.md)	 - Prints status of all registered repositories

