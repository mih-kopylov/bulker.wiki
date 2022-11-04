## bulker open

Opens repository page in a browser

### Synopsis

Opens repository page in a browser.
It's up to the OS to choose which browser is used to open the URL.

The following VCS platforms are supported:
- github.com
- bitbucket.org

```
bulker open [flags]
```

### Options

```
  -g, --group strings   Groups of the repositories to process
  -h, --help            help for open
  -n, --name strings    Names of the repositories to process. Can be regexp
  -p, --page RepoPage   A page to open. 
                        The following pages are supported: sources branches builds pulls (default sources)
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

