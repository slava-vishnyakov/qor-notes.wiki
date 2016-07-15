# qor-admin and go-bindata

Run in `bash`:

```sh
go-bindata -pkg qor_bindata_assetfs -prefix "$GOPATH/src/github.com/" \
    -o bindata/qor/assetfs.go $(find $GOPATH/src/github.com/qor \
                      -name 'views' | tr '\n' ',' | sed 's#,#/... #g')
```

Create `bindata/qor/adapter.go`:

```go
package qor_bindata_assetfs

import (
	"fmt"
	"log"
	"path/filepath"
	"strings"
)

type AssetFsAdapter struct {
}

func (a *AssetFsAdapter) RegisterPath(path string) error {
	// ignored
	return nil
}

func (a *AssetFsAdapter) Asset(name string) ([]byte, error) {
	matches, err := a.Glob(name)
	if err != nil {
		return nil, err
	}

	if len(matches) > 0 {
		return Asset(matches[0])
	}

	return nil, fmt.Errorf("Asset %s not found", name)
}

func (a *AssetFsAdapter) Glob(pattern string) (matches []string, err error) {
	fullPattern := filepath.Join("qor/*/views/", pattern)
	if strings.HasPrefix(pattern, "qor/") {
		fullPattern = pattern
	}

	var results []string
	for path := range _bindata {
		matched, err := filepath.Match(fullPattern, path)
		if err != nil {
			return nil, err
		}
		if matched {
			results = append(results, path)
		}
	}

	return results, nil
}

func (a *AssetFsAdapter) Compile() error {
	// not implemented
	return nil
}
```

Add to admin:

```
import qor_bindata "github.com/mediamarkt/process-alert/bindata/qor"
....
Admin.SetAssetFS(&qor_bindata.AssetFsAdapter{})
```