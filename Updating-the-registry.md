Basically, it goes like this:
````bash
cd "$GOPATH/src/github.com/just-install/registry"
git pull

cd "$GOPATH/src/github.com/just-install/just-install-updater-go"
git pull
go run main.go "$GOPATH/src/github.com/just-install/registry/just-install.json"

# check list of updated/unchanged, make sure it seems right

cd "$GOPATH/src/github.com/just-install/registry"
git add just-install.json
git commit -m "Update registry"
git push
````

Note: commit message generation will come soon, and this process will be automated soon.