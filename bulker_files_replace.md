## bulker files replace

Replaces files content

```
bulker files replace [flags]
```

### Options

```
  -c, --contains string      Regexp to search in the files for. 
                             Example: "text\s+(value)"
  -f, --files string         Glob files pattern to search. If not passed, all files will be processed.
                             See https://pkg.go.dev/path/filepath#Match for syntax (default "*")
  -g, --group strings        Groups of the repositories to process
  -h, --help                 help for replace
  -n, --name strings         Names of the repositories to process. Can be regexp
  -r, --replacement string   Value to insert instead of findings
  -t, --tag strings          Tags of the repositories to process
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

