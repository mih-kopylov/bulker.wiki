## bulker files search

Searches for files and file content

```
bulker files search [flags]
```

### Options

```
  -a, --after int         Number of following rows to print in addition to the matching ones. 
                          Only matters if "--pattern" and "--contains" are set.
  -b, --before int        Number of preceding rows to print in addition to the matching ones. 
                          Only matters if "--pattern" and "--contains" are set.
  -c, --contains string   Regexp to search in the files for. 
                          If passed, only repos with matching files will be returned.
                          Example: "text\s+(value)"
  -f, --files string      Glob files pattern to search. If not passed, all files will be processed.
                          See https://pkg.go.dev/path/filepath#Match for syntax (default "*")
  -g, --group strings     Groups of the repositories to process
  -h, --help              help for search
  -n, --name strings      Names of the repositories to process. Can be regexp
  -t, --tag strings       Tags of the repositories to process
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

* [bulker files](bulker_files.md)	 - Manages files in the repositories

