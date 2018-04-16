The rules are stored in [jiup/rules/rules.go](https://github.com/just-install/just-install-updater-go/blob/master/jiup/rules/rules.go).

The general format of a rule is:
````go
AddRule(
    pkgName string,
    v VersionExtractorFunc,
    d DownloadExtractorFunc,
)
````

To test your rule, run the following command: `go run jiup/rules/reachability-test/main.go -l the-name-of-the-package`. Make sure the download link and version shown are correct. **Do not submit your rule until you have tested it, as the updater will automatically run.**

## Version Extractors
### GitHub Release
GitHubReleaseVersionExtractor returns a VersionExtractorFunc for a GitHub release. It takes 3 arguments. The first and second are the username and repo. The third is the regexp to use on the git tag to get the version. It must contain 1 capture group for the version.

Example (hugo):
````go
GitHubReleaseVersionExtractor(
	"gohugoio",
	"hugo",
	Re("v(.+)"),
),
````


### Regexp
RegexpVersionExtractor returns a VersionExtractorFunc for a regular expression on a URL's contents. It takes 2 arguments. The first is the url, and the second is the regexp. The regexp must contain 1 capture group matching the version.

Example (7-Zip):
````go
RegexpVersionExtractor(
	"https://7-zip.org/download.html",
	Re("Download 7-Zip ([0-9][0-9].[0-9][0-9])"),
),
````

### HTML
Docs will come soon. Usually the regexp extractor is more useful and resilient to changes.

### Custom
The function needs to have the following signature: `func() (version string, err error)`. The x86_64DownloadLink can be nil is the app does not support 64-bit. Err should be returned if it is not possible to get a download link.

## Download Extractors
### GitHub Release
GitHubReleaseDownloadExtractor returns a DownloadExtractorFunc for a GitHub release. It takes 4 arguments. The first and second are the username and repo. The third is the regexp to match the filename for x86 (be specific enough to only match 1 file). The fourth can be nil (if no x86_64 version), or another regexp similar to the third argument.

Example (hugo):
````go
GitHubReleaseDownloadExtractor(
	"gohugoio",
	"hugo",
	Re("hugo_.+_Windows-32bit.zip"),
	Re("hugo_.+_Windows-64bit.zip"),
),
````

### Regexp
RegexpDownloadExtractor returns a DownloadExtractorFunc for a regular expression on a URL's contents. More docs will come soon.

### HTML
Docs will come soon. Usually the regexp extractor is more useful and resilient to changes.

### Template
TemplateDownloadExtractor to substitute the version into the URL. Use this only if the other options don't work, as it is more fragile. It accepts 2 arguments. The first is the template for x86, and the second (which can be blank for no 64-bit support) is the template for x64.

The following substitutions are made:
- {{.Version}} with the version
- {{.VersionU}} with the version with dots replaced with underscores
- {{.VersionN}} with the version with the dots removed

Use a custom function if this does not meet your needs.

### Custom
The function needs to have the following signature: `func(version string) (x86DownloadLink string, x86_64DownloadLink *string, err error)`. The x86_64DownloadLink can be nil is the app does not support 64-bit. Err should be returned if it is not possible to get a download link.

## Wrapper Functions
Wrapper functions wrap an extractor to modify it's output.

### UnderscoreToDot
UnderscoreToDot wraps a VersionExtractorFunc and replaces underscores in the version with dots.

## Helper Functions
Helper functions can be used with custom extractors.

### Re
Re creates a regular expression. See https://golang.org/pkg/regexp/syntax/ for more details.

Usage: `Re("the_regexp")`

### GetDoc
GetDoc gets the HTML document from a URL. See https://godoc.org/github.com/just-install/just-install-updater-go/jiup/rules/helpers#GetDoc for usage details, and https://godoc.org/github.com/PuerkitoBio/goquery for details about the document returned.

### GetURL
GetURL gets the contents of a URL as a byte array. See https://godoc.org/github.com/just-install/just-install-updater-go/jiup/rules/helpers#GetURL for usage details.

## Complete examples
You can find more in [jiup/rules/rules.go](https://github.com/just-install/just-install-updater-go/blob/master/jiup/rules/rules.go).

### 7-Zip
This rule demonstrates the regexp and template extractors.
````go
AddRule(
	"7zip",
	RegexpVersionExtractor(
		"https://7-zip.org/download.html",
		Re("Download 7-Zip ([0-9][0-9].[0-9][0-9])"),
	),
	TemplateDownloadExtractor(
		"https://www.7-zip.org/a/7z{{.VersionN}}.msi",
		"https://www.7-zip.org/a/7z{{.VersionN}}-x64.msi",
	),
)
````

### Hugo
This rule demonstrates the GitHub extractors.
````go
AddRule(
	"hugo",
	GitHubReleaseVersionExtractor(
		"gohugoio",
		"hugo",
		Re("v(.+)"),
	),
	GitHubReleaseDownloadExtractor(
		"gohugoio",
		"hugo",
		Re("hugo_.+_Windows-32bit.zip"),
		Re("hugo_.+_Windows-64bit.zip"),
	),
)
````

### TortoiseSVN
This rule demonstrates a common combination of the regexp and html extractors.
````go
AddRule(
	"tortoisesvn",
	RegexpVersionExtractor(
		"https://tortoisesvn.net/downloads.html",
		Re("The current version is ([0-9.]+)"),
	),
	HTMLDownloadExtractor(
		"https://tortoisesvn.net/downloads.html",
		true,
		"a[href*='win32-svn']",
		"a[href*='x64-svn']",
		"href",
		"href",
		Re("(.+TortoiseSVN-[0-9.]+-win32-svn-[0-9.]+.msi)"),
		Re("(.+TortoiseSVN-[0-9.]+-x64-svn-[0-9.]+.msi)"),
	),
)
````

### Cryptomator
This rule demonstrates the html extractors.
````go
AddRule(
	"cryptomator",
	HTMLVersionExtractor(
		"https://cryptomator.org/downloads",
		"meta[itemprop='softwareVersion']",
		"content",
		nil,
	),
	HTMLDownloadExtractor(
		"https://cryptomator.org/downloads",
		true,
		"#winDownload a[href$='.exe']:contains('32 Bit')",
		"#winDownload a[href$='.exe']:contains('64 Bit')",
		"href",
		"href",
		nil,
		nil,
	),
)
````

### CrystalDiskInfo
This rule demonstrates the flexibility and layering capabilities.
````go
AddRule(
	"crystaldisk-info",
	UnderscoreToDot(HTMLVersionExtractor(
		"https://osdn.net/projects/crystaldiskinfo/releases/",
		"a.pref-download-btn.pref-download-btn-win32[href]",
		"href",
		Re("CrystalDiskInfo([0-9_]+).zip"),
	)),
	func(version string) (string, *string, error) {
		vu := strings.Replace(version, ".", "_", -1)
		dlp, err := HTMLVersionExtractor(
			"https://osdn.net/projects/crystaldiskinfo/releases/",
			"a.pref-download-btn.pref-download-btn-win32[href]",
			"href",
			Re("downloads/([0-9]+/CrystalDiskInfo"+vu+").zip"),
		)()
		if err != nil {
			return "", nil, err
		}
		return "http://osdn.dl.osdn.jp/crystaldiskinfo/" + dlp + ".exe", nil, nil
	},
)
````