# Installation

## Requirements

- Go 1.21 or higher
- Compatible terminal (supports ANSI escape codes)

## Install via Go Modules

```bash
go get github.com/alperdrsnn/clime
```

## Verify Installation

Create a simple test file to verify the installation:

```go
// test.go
package main

import "github.com/alperdrsnn/clime"

func main() {
    clime.SuccessLine("Clime installed successfully! 🎉")
}
```

```bash
go run test.go
```

## Import in Your Project

```go
import "github.com/alperdrsnn/clime"
```

## Platform-Specific Notes

### Windows
- Works with Command Prompt, PowerShell, and Windows Terminal
- Native Windows API integration for better terminal detection

### macOS/Linux
- Full support for all terminal emulators
- Automatic TTY detection and sizing

## Next Steps

- Read the **[[Quick Start]]** guide
- Explore **[[Basic Examples]]**
- Check out the **[[Examples Gallery]]** 