# Boxes

Decorative containers and borders for organizing content and creating visual hierarchy.

## Basic Usage

### Simple Box
```go
box := clime.NewBox().
    WithTitle("Information").
    AddLine("System Status: Online").
    AddLine("Version: 1.0.0").
    AddText("This is a longer description that will be automatically wrapped.")

box.Println()
```

### Quick Boxes
```go
// Predefined status boxes
clime.PrintSuccessBox("Success", "Operation completed successfully!")
clime.PrintWarningBox("Warning", "Check your configuration.")
clime.PrintErrorBox("Error", "Something went wrong.")
clime.PrintInfoBox("Info", "Additional information here.")
```

## Box Styles

### Available Styles
```go
// Different border styles
box1 := clime.NewBox().WithStyle(clime.BoxStyleDefault)
box2 := clime.NewBox().WithStyle(clime.BoxStyleRounded)
box3 := clime.NewBox().WithStyle(clime.BoxStyleBold)
box4 := clime.NewBox().WithStyle(clime.BoxStyleDouble)
```

| Style | Description | Example |
|-------|-------------|---------|
| `BoxStyleDefault` | Standard borders | `┌─────┐` |
| `BoxStyleRounded` | Rounded corners | `╭─────╮` |
| `BoxStyleBold` | Thick borders | `┏━━━━━┓` |
| `BoxStyleDouble` | Double-line borders | `╔═════╗` |

## Customization

### Colors and Styling
```go
box := clime.NewBox().
    WithTitle("Styled Box").
    WithTitleColor(clime.BoldColor.Add(clime.BlueColor)).
    WithBorderColor(clime.CyanColor).
    WithContentColor(clime.WhiteColor).
    WithBackgroundColor(clime.BgBlackColor)
```

### Size and Positioning
```go
box := clime.NewBox().
    WithWidth(50).
    WithHeight(10).
    WithPadding(2).
    WithMargin(1).
    WithCentered(true)
```

### Responsive Sizing
```go
box := clime.NewBox().
    WithSmartWidth(0.8).  // 80% of terminal width
    WithTitle("Responsive Box").
    AddLine("This box adapts to terminal size")
```

## Content Management

### Adding Content
```go
box := clime.NewBox().
    WithTitle("Content Examples").
    AddLine("Single line of text").
    AddEmptyLine().
    AddText("This is a longer paragraph that will be automatically wrapped to fit within the box boundaries.").
    AddEmptyLine().
    AddLines([]string{
        "Multiple",
        "lines",
        "at once"
    })
```

### Formatted Content
```go
box := clime.NewBox().
    WithTitle("Formatted Content").
    AddFormattedLine("Status: %s", clime.Success.Sprint("Online")).
    AddFormattedLine("Users: %s", clime.BoldColor.Sprint("1,234")).
    AddFormattedLine("Uptime: %s", clime.CyanColor.Sprint("15 days"))
```

## Advanced Features

### Multi-Column Boxes
```go
box := clime.NewBox().
    WithTitle("Two Column Layout").
    WithColumns(2).
    AddColumnContent(0, "Left Column\nContent here").
    AddColumnContent(1, "Right Column\nMore content")
```

### Nested Boxes
```go
outerBox := clime.NewBox().
    WithTitle("Outer Container").
    WithWidth(60)

innerBox := clime.NewBox().
    WithTitle("Inner Box").
    WithWidth(50).
    AddLine("Nested content")

outerBox.AddBox(innerBox)
outerBox.Println()
```

### Progress Box
```go
func ShowProgressBox() {
    box := clime.NewBox().
        WithTitle("Installation Progress").
        WithBorderColor(clime.BlueColor)
    
    steps := []string{
        "Downloading packages...",
        "Installing dependencies...",
        "Configuring system...",
        "Running tests...",
        "Finalizing setup...",
    }
    
    for i, step := range steps {
        box.Clear()
        for j, s := range steps {
            if j < i {
                box.AddFormattedLine("✓ %s", clime.Success.Sprint(s))
            } else if j == i {
                box.AddFormattedLine("→ %s", clime.Info.Sprint(s))
            } else {
                box.AddFormattedLine("  %s", clime.BrightBlackColor.Sprint(s))
            }
        }
        box.Print()
        time.Sleep(1 * time.Second)
    }
}
```

## Responsive Configuration

### Breakpoint-Based Styling
```go
box := clime.NewBox().
    WithTitle("Responsive Box").
    WithResponsiveConfig(clime.ResponsiveConfig{
        XS: &clime.ElementConfig{Width: 30, Padding: 1, Compact: true},
        SM: &clime.ElementConfig{Width: 40, Padding: 2},
        MD: &clime.ElementConfig{Width: 60, Padding: 2},
        LG: &clime.ElementConfig{Width: 80, Padding: 3},
        XL: &clime.ElementConfig{Width: 100, Padding: 3, ShowFull: true},
    })
```

## Use Cases

### System Dashboard
```go
func ShowSystemDashboard() {
    // Header box
    clime.NewBox().
        WithTitle("System Dashboard").
        WithBorderColor(clime.BlueColor).
        WithCentered(true).
        AddLine("Server monitoring and status").
        Println()
    
    // Status boxes in a row
    statusBoxes := []*clime.Box{
        clime.NewBox().WithTitle("CPU").AddLine("45%").AddLine("Normal"),
        clime.NewBox().WithTitle("Memory").AddLine("2.1GB").AddLine("OK"),
        clime.NewBox().WithTitle("Disk").AddLine("156GB").AddLine("Available"),
    }
    
    // Print boxes side by side
    clime.PrintBoxesInRow(statusBoxes...)
}
```

### Configuration Display
```go
config := clime.NewBox().
    WithTitle("Application Configuration").
    WithStyle(clime.BoxStyleRounded).
    WithBorderColor(clime.GreenColor).
    AddFormattedLine("Environment: %s", clime.BoldColor.Sprint("production")).
    AddFormattedLine("Database: %s", clime.Info.Sprint("postgresql://...")).
    AddFormattedLine("Port: %s", clime.YellowColor.Sprint("8080")).
    AddFormattedLine("Debug: %s", clime.Error.Sprint("false"))

config.Println()
```

![Boxes Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/box.png)

## Best Practices

1. **Use titles** to clearly identify box content
2. **Choose appropriate styles** for your application theme
3. **Use responsive sizing** for different terminals
4. **Group related content** in boxes
5. **Don't overcrowd** - leave white space for readability

## Related Topics

- **[[Responsive Design]]** - For adaptive box sizing
- **[[Colors and Formatting]]** - For styling options
- **[[Banners]]** - For status messages
- **[[Tables]]** - For structured data display 