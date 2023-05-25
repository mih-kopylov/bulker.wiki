## bulker properties get

Find property value in matching files

### Synopsis

Find property value in matching files.

If a repository doesn't contain any file matching file pattern, the repository won't be printed.
If a repository contains files matching file pattern, but none of the files contain path pattern, 
the repository won't be printed.

Examples.

The command below will print verison of the parent pom in all repositories that have pom.xml in root directory:

    bulker props get -f pom.xml -p $.parent.version

The command below will search for Spring applications and print their names: 

    bulker props get -f src/**/application.yaml -p $.spring.application.name



```
bulker properties get [flags]
```

### Options

```
  -f, --files string    Glob files pattern to search properties for.
                        See https://pkg.go.dev/path/filepath#Match for syntax
  -g, --group strings   Groups of the repositories to process
  -h, --help            help for get
  -n, --name strings    Names of the repositories to process. Can be regexp
  -p, --path string     Property path. Similar to JsonPath, but very simplified. Dot separated chain of nodes, 
                        starts with "$" as a root.
                        Example: "$.app.reload.enabled"
  -t, --tag strings     Tags of the repositories to process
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

* [bulker properties](bulker_properties.md)	 - Manages configuration properties in different file formats

