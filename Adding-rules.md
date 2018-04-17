The rules are stored in [jiup/rules/rules.go](https://github.com/just-install/just-install-updater-go/blob/master/jiup/rules/rules.go).

The general format of a rule is:
````go
Rule(pkgName string,
    v VersionExtractorFunc,
    d DownloadExtractorFunc,
)
````

To test your rule, run the following command: `go run jiup/rules/reachability-test/main.go -l the-name-of-the-package`. Make sure the download link and version shown are correct. **Do not submit your rule until you have tested it, as the updater will automatically run.**

The rest of the docs are coming soon. For now, look in the rules file for examples.