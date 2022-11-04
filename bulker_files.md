## bulker files

Manages files in the repositories

### Options

```
  -h, --help   help for files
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
* [bulker files copy](bulker_files_copy.md)	 - Copy source file into target
* [bulker files remove](bulker_files_remove.md)	 - Remove all files matching pattern
* [bulker files rename](bulker_files_rename.md)	 - Rename source file into target
* [bulker files replace](bulker_files_replace.md)	 - Replaces files content
* [bulker files search](bulker_files_search.md)	 - Searches for files and file content

