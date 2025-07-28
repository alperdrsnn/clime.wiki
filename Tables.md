# Tables

Beautiful data tables with column styling, alignment, and color support.

## Basic Usage

### Simple Table
```go
table := clime.NewTable().
    AddColumn("Name").
    AddColumn("Status").
    AddColumn("Progress").
    AddRow("Task 1", "Completed", "100%").
    AddRow("Task 2", "In Progress", "75%").
    AddRow("Task 3", "Pending", "0%")

table.Print()
```

### Quick Table
```go
// For simple data display
data := [][]string{
    {"Name", "Age", "City"},
    {"Alice", "30", "New York"},
    {"Bob", "25", "San Francisco"},
    {"Charlie", "35", "Chicago"},
}
clime.PrintTable(data)
```

## Column Configuration

### Column Alignment
```go
table := clime.NewTable().
    AddColumn("Left").SetColumnAlign(0, clime.AlignLeft).
    AddColumn("Center").SetColumnAlign(1, clime.AlignCenter).
    AddColumn("Right").SetColumnAlign(2, clime.AlignRight)
```

### Column Colors
```go
table := clime.NewTable().
    AddColumn("Name").
    AddColumn("Status").SetColumnColor(1, clime.GreenColor).
    AddColumn("Error").SetColumnColor(2, clime.RedColor)
```

### Column Width
```go
table := clime.NewTable().
    AddColumn("ID").SetColumnWidth(0, 5).
    AddColumn("Description").SetColumnWidth(1, 30).
    AddColumn("Status").SetColumnWidth(2, 10)
```

## Styling Options

### Table Borders
```go
table := clime.NewTable().
    WithBorder(true).
    WithBorderColor(clime.BlueColor).
    WithBorderStyle(clime.BorderStyleRounded)
```

### Header Styling
```go
table := clime.NewTable().
    WithHeaderColor(clime.BoldColor.Add(clime.WhiteColor)).
    WithHeaderBackground(clime.BgBlueColor)
```

### Row Styling
```go
table := clime.NewTable().
    WithAlternatingRows(true).
    WithRowColor1(clime.WhiteColor).
    WithRowColor2(clime.BrightBlackColor)
```

## Advanced Features

### Custom Cell Colors
```go
table := clime.NewTable().
    AddColumn("Name").
    AddColumn("Status").
    AddColumn("Score")

// Add rows with custom cell colors
table.AddRowWithColors(
    []string{"Alice", "Active", "95"},
    []clime.Color{clime.WhiteColor, clime.GreenColor, clime.YellowColor}
)
```

### Conditional Formatting
```go
func AddStatusRow(table *clime.Table, name, status, score string) {
    var statusColor clime.Color
    switch status {
    case "Active":
        statusColor = clime.GreenColor
    case "Inactive":
        statusColor = clime.RedColor
    default:
        statusColor = clime.YellowColor
    }
    
    table.AddRowWithColors(
        []string{name, status, score},
        []clime.Color{clime.WhiteColor, statusColor, clime.WhiteColor}
    )
}
```

### Responsive Tables
```go
table := clime.NewTable().
    WithSmartWidth(0.9).  // 90% of terminal width
    WithResponsiveConfig(clime.ResponsiveConfig{
        XS: &clime.ElementConfig{Compact: true, HideColumns: []int{2, 3}},
        SM: &clime.ElementConfig{HideColumns: []int{3}},
        MD: &clime.ElementConfig{},
        LG: &clime.ElementConfig{ShowFull: true},
    })
```

## Data Examples

### Server Status Table
```go
table := clime.NewTable().
    AddColumn("Server").
    AddColumn("Status").SetColumnColor(1, clime.GreenColor).
    AddColumn("CPU").SetColumnAlign(2, clime.AlignRight).
    AddColumn("Memory").SetColumnAlign(3, clime.AlignRight).
    AddColumn("Uptime")

table.AddRow("web-01", "Online", "45%", "2.1GB", "15d 4h")
table.AddRow("web-02", "Online", "32%", "1.8GB", "15d 4h")
table.AddRow("db-01", "Maintenance", "0%", "0GB", "0d 0h")

table.Print()
```

### Performance Metrics
```go
table := clime.NewTable().
    WithTitle("Performance Metrics").
    AddColumn("Metric").
    AddColumn("Current").SetColumnAlign(1, clime.AlignRight).
    AddColumn("Target").SetColumnAlign(2, clime.AlignRight).
    AddColumn("Status")

// Add rows with conditional coloring
metrics := []struct {
    name, current, target, status string
    statusColor clime.Color
}{
    {"Response Time", "245ms", "< 300ms", "✓ Good", clime.GreenColor},
    {"Throughput", "1,250 rps", "> 1,000 rps", "✓ Good", clime.GreenColor},
    {"Error Rate", "0.15%", "< 1%", "✓ Good", clime.GreenColor},
    {"CPU Usage", "85%", "< 80%", "⚠ High", clime.YellowColor},
}

for _, metric := range metrics {
    table.AddRowWithColors(
        []string{metric.name, metric.current, metric.target, metric.status},
        []clime.Color{clime.WhiteColor, clime.WhiteColor, clime.WhiteColor, metric.statusColor}
    )
}

table.Print()
```

![Tables Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/tables.png)

## Best Practices

1. **Use clear column headers** that describe the data
2. **Align numeric data to the right** for easier reading
3. **Use colors sparingly** to highlight important information
4. **Consider terminal width** when designing tables
5. **Use responsive features** for different screen sizes

## Related Topics

- **[[Responsive Design]]** - For adaptive table layouts
- **[[Colors and Formatting]]** - For styling options
- **[[Boxes]]** - For table containers 