# Spinners

Beautiful loading animations and status indicators for long-running operations.

## Basic Usage

### Simple Spinner
```go
spinner := clime.NewSpinner().
    WithMessage("Loading...").
    Start()

// Do your work here
time.Sleep(3 * time.Second)

spinner.Success("Complete!")
```

### Quick Spinner
```go
// For simple cases
clime.SpinWhile("Processing...", func() {
    // Your work here
    time.Sleep(2 * time.Second)
})
```

## Customization

### Message and Color
```go
spinner := clime.NewSpinner().
    WithMessage("Downloading files...").
    WithColor(clime.BlueColor).
    Start()

time.Sleep(2 * time.Second)
spinner.UpdateMessage("Installing packages...")
time.Sleep(2 * time.Second)
spinner.Success("Installation complete!")
```

### Spinner Styles
```go
// Different visual styles
spinner1 := clime.NewSpinner().
    WithStyle(clime.SpinnerDefault).
    WithMessage("Default style").
    Start()

spinner2 := clime.NewSpinner().
    WithStyle(clime.SpinnerClock).
    WithMessage("Clock style").
    Start()

spinner3 := clime.NewSpinner().
    WithStyle(clime.SpinnerDots).
    WithMessage("Dots style").
    Start()

spinner4 := clime.NewSpinner().
    WithStyle(clime.SpinnerArrow).
    WithMessage("Arrow style").
    Start()
```

## Available Styles

| Style | Description | Animation |
|-------|-------------|-----------|
| `SpinnerDefault` | Classic spinning line | `\|/-\` |
| `SpinnerClock` | Clock-like rotation | `🕐🕑🕒🕓` |
| `SpinnerDots` | Bouncing dots | `⠋⠙⠹⠸⠼` |
| `SpinnerArrow` | Rotating arrow | `←↖↑↗→↘↓↙` |
| `SpinnerModern` | Modern style | `◐◓◑◒` |

## Completion States

### Success
```go
spinner := clime.NewSpinner().WithMessage("Processing...").Start()
time.Sleep(2 * time.Second)
spinner.Success("Process completed successfully!")
```

### Error
```go
spinner := clime.NewSpinner().WithMessage("Connecting...").Start()
time.Sleep(2 * time.Second)
spinner.Error("Connection failed!")
```

### Warning
```go
spinner := clime.NewSpinner().WithMessage("Validating...").Start()
time.Sleep(2 * time.Second)
spinner.Warning("Validation completed with warnings")
```

### Custom Stop
```go
spinner := clime.NewSpinner().WithMessage("Working...").Start()
time.Sleep(2 * time.Second)
spinner.Stop()
clime.InfoLine("Process stopped by user")
```

## Dynamic Updates

### Updating Messages
```go
spinner := clime.NewSpinner().WithMessage("Step 1: Initializing...").Start()
time.Sleep(1 * time.Second)

spinner.UpdateMessage("Step 2: Processing data...")
time.Sleep(2 * time.Second)

spinner.UpdateMessage("Step 3: Finalizing...")
time.Sleep(1 * time.Second)

spinner.Success("All steps completed!")
```

### Updating Colors
```go
spinner := clime.NewSpinner().
    WithMessage("Starting...").
    WithColor(clime.BlueColor).
    Start()

time.Sleep(1 * time.Second)
spinner.UpdateColor(clime.YellowColor)
spinner.UpdateMessage("In progress...")

time.Sleep(2 * time.Second)
spinner.UpdateColor(clime.GreenColor)
spinner.Success("Finished!")
```

## Advanced Examples

### Multi-stage Process
```go
func DeployApplication() {
    // Stage 1
    spinner := clime.NewSpinner().
        WithMessage("📦 Building application...").
        WithColor(clime.BlueColor).
        Start()
    time.Sleep(2 * time.Second)
    
    // Stage 2
    spinner.UpdateMessage("🚀 Deploying to server...")
    spinner.UpdateColor(clime.YellowColor)
    time.Sleep(3 * time.Second)
    
    // Stage 3
    spinner.UpdateMessage("✅ Running health checks...")
    spinner.UpdateColor(clime.GreenColor)
    time.Sleep(1 * time.Second)
    
    spinner.Success("🎉 Deployment successful!")
}
```

### Error Handling
```go
func ProcessWithErrorHandling() {
    spinner := clime.NewSpinner().
        WithMessage("Processing data...").
        Start()
    
    err := doSomeWork()
    if err != nil {
        spinner.Error(fmt.Sprintf("Failed: %v", err))
        return
    }
    
    spinner.Success("Data processed successfully!")
}
```

![Spinners Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/spinners.gif)

## Best Practices

1. **Use meaningful messages** that describe what's happening
2. **Update messages** for long processes with multiple steps
3. **Always stop the spinner** with success, error, or warning
4. **Choose appropriate styles** for your application's theme
5. **Don't use spinners for very short operations** (< 500ms)

## Related Topics

- **[[Progress Bars]]** - For measurable progress
- **[[Colors and Formatting]]** - For styling options
- **[[Terminal Utilities]]** - For cursor management 