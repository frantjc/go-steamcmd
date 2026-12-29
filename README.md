# go-steamcmd [![CI](https://github.com/frantjc/go-steamcmd/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/frantjc/go-steamcmd/actions) [![godoc](https://pkg.go.dev/badge/github.com/frantjc/go-steamcmd.svg)](https://pkg.go.dev/github.com/frantjc/go-steamcmd) [![license](https://img.shields.io/github/license/frantjc/go-steamcmd)](LICENSE)

[Go](https://go.dev) module to download and interact with Valve's Steam's [`steamcmd`](https://developer.valvesoftware.com/wiki/SteamCMD).

## Install

```sh
go get github.com/frantjc/go-steamcmd
```

## Use

```go
package main

import (
	"context"
	"fmt"

	"github.com/frantjc/go-steamcmd"
)

func main() {
	// Install the Valheim Dedicated Server, Steam app 896660, to ./valheim.
	if err := steamcmd.Run(context.Background(),
		steamcmd.ForceInstallDir("./valheim"),
		steamcmd.Login{},
		steamcmd.AppUpdate{AppID: 896660},
	); err != nil {
		panic(err)
	}

	fmt.Println("installed the Valheim Dedicated Server to ./valheim")
}
```

See more examples in the [tests](steamcmd_test.go).
