## bulker git

Runs git operations on the repositories

### Options

```
  -h, --help   help for git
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
* [bulker git branches](bulker_git_branches.md)	 - Manages git branches
* [bulker git clone](bulker_git_clone.md)	 - Clones the configured repositories out if they have not been yet
* [bulker git commit](bulker_git_commit.md)	 - Commit changes
* [bulker git fetch](bulker_git_fetch.md)	 - Fetch changes from remote
* [bulker git pull](bulker_git_pull.md)	 - Pull changes from remote
* [bulker git push](bulker_git_push.md)	 - Push branches to remote

