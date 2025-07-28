# Quick Start

Get up and running with Clime in just a few minutes!

## Your First Clime App

Create a new Go file and add this code:

```go
package main

import (
    "fmt"
    "time"
    "github.com/alperdrsnn/clime"
)

func main() {
    // Welcome header
    clime.Header("Welcome to My App")
    
    // Colored messages
    clime.SuccessLine("Application started successfully!")
    clime.InfoLine("Loading configuration...")
    
    // Spinner with custom message
    spinner := clime.NewSpinner().
        WithMessage("Initializing...").
        WithColor(clime.BlueColor).
        Start()
    time.Sleep(2 * time.Second)
    spinner.Success("Initialization complete!")
    
    // Progress bar
    bar := clime.NewProgressBar(100).
        WithLabel("Processing").
        ShowETA(true)
        
    for i := 0; i <= 100; i += 10 {
        bar.Set(int64(i))
        bar.Print()
        time.Sleep(200 * time.Millisecond)
    }
    bar.Finish()
    
    // Interactive input
    name, _ := clime.Ask("What's your name?")
    clime.SuccessLine(fmt.Sprintf("Hello, %s! 👋", name))
    
    // Responsive box
    clime.NewBox().
        WithTitle("Responsive Demo").
        WithSmartWidth(0.8).
        AddLine("This box adapts to your terminal size!").
        AddLine("Try resizing your terminal and running again.").
        Println()
}
```

## Run Your App

```bash
go run main.go
```

![Quick Start Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/quick-start.gif)

## Key Concepts

### 1. **Simple Functions**
Use quick functions for immediate output:
```go
clime.SuccessLine("Success!")
clime.ErrorLine("Error occurred")
clime.InfoLine("Information")
```

### 2. **Builder Pattern**
Most components use the builder pattern:
```go
spinner := clime.NewSpinner().
    WithMessage("Loading...").
    WithColor(clime.GreenColor).
    Start()
```

### 3. **Method Chaining**
Chain methods for cleaner code:
```go
box := clime.NewBox().
    WithTitle("My Box").
    WithBorderColor(clime.BlueColor).
    AddLine("Content here").
    Println()
```

## What's Next?

- Explore **[[Colors and Formatting]]** for text styling
- Learn about **[[Interactive Components]]** for user input
- Check out **[[Responsive Design]]** for adaptive layouts
- Browse the **[[Examples Gallery]]** for inspiration

## Common Patterns

### Loading States
```go
spinner := clime.NewSpinner().WithMessage("Processing...").Start()
// ... do work ...
spinner.Success("Complete!")
```

### User Interaction
```go
name, _ := clime.Ask("Enter name:")
email, _ := clime.AskEmail("Enter email:")
confirmed, _ := clime.AskConfirm("Continue?", true)
```

### Status Messages
```go
clime.SuccessBanner("Operation completed!")
clime.WarningBanner("Check configuration")
clime.ErrorBanner("Connection failed")
``` 