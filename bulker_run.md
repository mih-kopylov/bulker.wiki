## bulker run

Runs a custom command against each repository

### Synopsis

Runs a custom command against each repository.
In order to pass the command to execute with its options, use "-- <command> [options]" notation, 
according to POSIX standard

See https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap12.html#tag_12_02 :: Guideline 10

Example: "bulker run -- mvn -B -q clean"

```
bulker run [flags]
```

### Options

```
  -g, --group strings   Groups of the repositories to process
  -h, --help            help for run
  -n, --name strings    Names of the repositories to process. Can be regexp
  -t, --tag strings     Tags of the repositories to process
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

