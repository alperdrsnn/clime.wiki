# Banners

Eye-catching status messages and alerts with icons and styled borders.

## Basic Usage

### Quick Banners
```go
clime.SuccessBanner("Operation completed successfully!")
clime.WarningBanner("Please review the following items.")
clime.ErrorBanner("Failed to connect to the server.")
clime.InfoBanner("New update available.")
```

### Custom Banner
```go
banner := clime.NewBanner("Custom Message", clime.BannerInfo).
    WithStyle(clime.BannerStyleDouble).
    WithColor(clime.CyanColor).
    WithIcon("🚀")

banner.Println()
```

## Banner Types

### Semantic Types
```go
// Success banner - green with checkmark
clime.NewBanner("Success message", clime.BannerSuccess).Println()

// Warning banner - yellow with warning icon
clime.NewBanner("Warning message", clime.BannerWarning).Println()

// Error banner - red with X icon
clime.NewBanner("Error message", clime.BannerError).Println()

// Info banner - blue with info icon
clime.NewBanner("Info message", clime.BannerInfo).Println()
```

| Type | Default Color | Default Icon | Use Case |
|------|---------------|--------------|----------|
| `BannerSuccess` | Green | ✓ | Successful operations |
| `BannerWarning` | Yellow | ⚠ | Warnings and cautions |
| `BannerError` | Red | ✗ | Errors and failures |
| `BannerInfo` | Blue | ℹ | Information and tips |

## Styling Options

### Banner Styles
```go
// Different border styles
banner1 := clime.NewBanner("Message", clime.BannerInfo).
    WithStyle(clime.BannerStyleSingle)

banner2 := clime.NewBanner("Message", clime.BannerInfo).
    WithStyle(clime.BannerStyleDouble)

banner3 := clime.NewBanner("Message", clime.BannerInfo).
    WithStyle(clime.BannerStyleThick)
```

### Custom Colors and Icons
```go
banner := clime.NewBanner("Deployment Complete", clime.BannerSuccess).
    WithColor(clime.BrightGreenColor).
    WithIcon("🚀").
    WithStyle(clime.BannerStyleDouble)
```

### Responsive Banners
```go
banner := clime.NewBanner("Responsive Banner", clime.BannerInfo).
    WithSmartWidth(0.9).  // 90% of terminal width
    WithCentered(true)
```

## Advanced Features

### Multi-line Banners
```go
banner := clime.NewBanner("", clime.BannerSuccess).
    WithIcon("🎉").
    AddLine("Deployment Successful!").
    AddLine("").
    AddLine("• Application: myapp-v1.2.3").
    AddLine("• Environment: production").
    AddLine("• URL: https://myapp.com")
```

### Animated Banners
```go
func ShowProgressBanner() {
    banner := clime.NewBanner("Processing", clime.BannerInfo)
    
    icons := []string{"⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"}
    
    for i := 0; i < 20; i++ {
        banner.WithIcon(icons[i%len(icons)])
        banner.Print()
        time.Sleep(100 * time.Millisecond)
        clime.ClearLine()
        clime.MoveCursorUp(1)
    }
    
    // Final success banner
    clime.SuccessBanner("Processing complete!")
}
```

## Use Cases

### Application Startup
```go
func ShowStartupBanners() {
    clime.InfoBanner("Starting MyApp v1.2.3...")
    time.Sleep(1 * time.Second)
    
    clime.SuccessBanner("Database connected successfully")
    time.Sleep(500 * time.Millisecond)
    
    clime.SuccessBanner("Cache initialized")
    time.Sleep(500 * time.Millisecond)
    
    clime.NewBanner("", clime.BannerSuccess).
        WithIcon("🚀").
        AddLine("Application Ready!").
        AddLine("Listening on port 8080").
        Println()
}
```

### Error Reporting
```go
func HandleError(err error) {
    clime.ErrorBanner(fmt.Sprintf("Operation failed: %v", err))
    
    clime.NewBanner("", clime.BannerInfo).
        WithIcon("💡").
        AddLine("Troubleshooting Tips:").
        AddLine("• Check your network connection").
        AddLine("• Verify your credentials").
        AddLine("• Try again in a few minutes").
        Println()
}
```

### System Notifications
```go
func ShowSystemNotification(message string, priority string) {
    switch priority {
    case "high":
        clime.ErrorBanner(message)
    case "medium":
        clime.WarningBanner(message)
    case "low":
        clime.InfoBanner(message)
    default:
        clime.InfoBanner(message)
    }
}
```

![Banners Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/banners.png)

## Best Practices

1. **Use appropriate types** for semantic meaning
2. **Keep messages concise** but informative
3. **Use icons sparingly** - they should add value
4. **Consider terminal width** when designing banners
5. **Group related information** in multi-line banners

## Related Topics

- **[[Colors and Formatting]]** - For text styling
- **[[Boxes]]** - For more complex layouts
- **[[Responsive Design]]** - For adaptive sizing
- **[[Terminal Utilities]]** - For positioning and clearing 