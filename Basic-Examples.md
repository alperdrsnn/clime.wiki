# Basic Examples

This page provides simple, beginner-friendly examples of Clime's core features. Each example is self-contained and demonstrates a specific component or functionality.

## Text Output and Colors

### Basic Colored Text
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    clime.SuccessLine("✓ Operation completed successfully!")
    clime.ErrorLine("✗ Something went wrong")
    clime.WarningLine("⚠ Please check your input")
    clime.InfoLine("ℹ Processing your request...")
}
```

### Custom Colors
```go
package main

import (
    "fmt"
    "github.com/alperdrsnn/clime"
)

func main() {
    fmt.Println(clime.RedColor.Sprint("This is red text"))
    fmt.Println(clime.GreenColor.Sprint("This is green text"))
    fmt.Println(clime.BlueColor.Sprint("This is blue text"))
    
    // Bright colors
    fmt.Println(clime.BrightYellowColor.Sprint("This is bright yellow"))
    
    // Text styling
    fmt.Println(clime.BoldStyle.Sprint("Bold text"))
    fmt.Println(clime.ItalicStyle.Sprint("Italic text"))
}
```

## Simple Spinner

### Basic Loading Spinner
```go
package main

import (
    "time"
    "github.com/alperdrsnn/clime"
)

func main() {
    spinner := clime.NewSpinner().
        WithMessage("Loading...").
        Start()
    
    // Simulate work
    time.Sleep(3 * time.Second)
    
    spinner.Success("Loaded successfully!")
}
```

### Colored Spinner
```go
package main

import (
    "time"
    "github.com/alperdrsnn/clime"
)

func main() {
    spinner := clime.NewSpinner().
        WithMessage("Processing data...").
        WithColor(clime.BlueColor).
        Start()
    
    time.Sleep(2 * time.Second)
    spinner.Success("Data processed!")
}
```

## Progress Bar

### Simple Progress Bar
```go
package main

import (
    "time"
    "github.com/alperdrsnn/clime"
)

func main() {
    bar := clime.NewProgressBar(100).
        WithLabel("Downloading")
    
    for i := 0; i <= 100; i += 10 {
        bar.Set(int64(i))
        bar.Print()
        time.Sleep(200 * time.Millisecond)
    }
    
    bar.Finish()
}
```

## User Input

### Ask for Text Input
```go
package main

import (
    "fmt"
    "github.com/alperdrsnn/clime"
)

func main() {
    name, err := clime.Ask("What's your name?")
    if err != nil {
        clime.ErrorLine("Error reading input")
        return
    }
    
    clime.SuccessLine(fmt.Sprintf("Hello, %s!", name))
}
```

### Yes/No Confirmation
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    confirmed, err := clime.AskConfirm("Do you want to continue?", true)
    if err != nil {
        clime.ErrorLine("Error reading input")
        return
    }
    
    if confirmed {
        clime.SuccessLine("Continuing...")
    } else {
        clime.InfoLine("Operation cancelled")
    }
}
```

### Multiple Choice Selection
```go
package main

import (
    "fmt"
    "github.com/alperdrsnn/clime"
)

func main() {
    options := []string{"Option 1", "Option 2", "Option 3"}
    choice, err := clime.AskChoice("Choose an option:", options...)
    if err != nil {
        clime.ErrorLine("Error reading selection")
        return
    }
    
    clime.SuccessLine(fmt.Sprintf("You selected: %s", choice))
}
```

## Simple Box

### Basic Information Box
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    clime.NewBox().
        WithTitle("System Status").
        AddLine("Status: Online").
        AddLine("Version: 1.0.0").
        AddLine("Uptime: 24 hours").
        Println()
}
```

### Colored Box
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    clime.NewBox().
        WithTitle("Success").
        WithBorderColor(clime.GreenColor).
        WithTitleColor(clime.GreenColor).
        AddLine("✓ All tests passed").
        AddLine("✓ Build successful").
        Println()
}
```

## Simple Table

### Basic Data Table
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    table := clime.NewTable().
        AddColumn("Name").
        AddColumn("Age").
        AddColumn("City").
        AddRow("Alice", "25", "New York").
        AddRow("Bob", "30", "London").
        AddRow("Charlie", "35", "Tokyo")
    
    table.Print()
}
```

## Banners

### Quick Status Banners
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    clime.SuccessBanner("Setup completed successfully!")
    clime.WarningBanner("Configuration file not found, using defaults")
    clime.ErrorBanner("Failed to connect to database")
    clime.InfoBanner("New update available")
}
```

## Header and Sections

### Application Headers
```go
package main

import "github.com/alperdrsnn/clime"

func main() {
    clime.Header("My Application")
    clime.Subheader("Configuration")
    
    clime.InfoLine("Setting up configuration...")
    
    clime.Subheader("Database")
    clime.SuccessLine("Connected to database")
    
    clime.Subheader("Complete")
    clime.SuccessLine("Application ready!")
}
```

## Running the Examples

To run any of these examples:

1. Save the code to a `.go` file (e.g., `example.go`)
2. Make sure you have Clime installed: `go get github.com/alperdrsnn/clime`
3. Run the example: `go run example.go`

## Next Steps

Once you're comfortable with these basic examples, explore more advanced features:

- **[[Quick Start]]** - Build your first complete application
- **[[Interactive Example]]** - See all components working together  
- **[[Examples Gallery]]** - More complex use cases and patterns
- **[[Colors and Formatting]]** - Advanced text styling
- **[[Responsive Design]]** - Making your UI adapt to terminal sizes

---
*For more examples, check the [examples directory](https://github.com/alperdrsnn/clime/tree/main/examples) in the GitHub repository.* 