## bulker git branches

Manages git branches

### Options

```
  -h, --help   help for branches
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

* [bulker git](bulker_git.md)	 - Runs git operations on the repositories
* [bulker git branches checkout](bulker_git_branches_checkout.md)	 - Switch repository to the provided branch
* [bulker git branches clean](bulker_git_branches_clean.md)	 - Remove all branches that are merged to default one
* [bulker git branches create](bulker_git_branches_create.md)	 - Create a new branch and switch repository to it
* [bulker git branches list](bulker_git_branches_list.md)	 - Prints a list of repository branches
* [bulker git branches remove](bulker_git_branches_remove.md)	 - Remove a branch
* [bulker git branches stale](bulker_git_branches_stale.md)	 - Prints a list of stale repository branches

