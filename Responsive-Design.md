# Responsive Design

Adaptive layouts that automatically adjust to different terminal sizes for optimal user experience.

## Breakpoint System

### Understanding Breakpoints
Clime uses 5 breakpoints to categorize terminal widths:

```go
XS: 0-59 chars    // Very small (mobile terminal, narrow SSH)
SM: 60-79 chars   // Small (default terminal)  
MD: 80-119 chars  // Medium (standard terminal)
LG: 120-159 chars // Large (wide terminal)
XL: 160+ chars    // Extra Large (ultra-wide displays)
```

### Detecting Current Breakpoint
```go
// Check current breakpoint
if clime.IsXS() {
    clime.InfoLine("Very small terminal detected")
} else if clime.IsSM() {
    clime.InfoLine("Small terminal detected")
} else if clime.IsMD() {
    clime.InfoLine("Medium terminal detected")
} else if clime.IsLG() {
    clime.InfoLine("Large terminal detected")
} else if clime.IsXL() {
    clime.InfoLine("Extra large terminal detected")
}

// Combined checks
if clime.IsMDOrLarger() {
    clime.InfoLine("Medium or larger terminal")
}

if clime.IsLGOrSmaller() {
    clime.InfoLine("Large or smaller terminal")
}
```

## Smart Sizing Functions

### SmartWidth
Automatically calculates element width based on terminal size:

```go
// 80% of terminal width with responsive margins
box := clime.NewBox().
    WithSmartWidth(0.8).  // 80% of available width
    WithTitle("Responsive Box").
    AddLine("This box adapts to terminal size")

// Results in different breakpoints:
// XS (50 chars): width = 40 chars (80% of 50)
// MD (100 chars): width = 80 chars (80% of 100)
// XL (200 chars): width = 160 chars (80% of 200)
```

### SmartPadding
Adaptive padding that scales with screen size:

```go
padding := clime.SmartPadding()
// XS: 0 padding
// SM: 1 padding  
// MD: 1 padding
// LG: 2 padding
// XL: 2 padding

box := clime.NewBox().
    WithPadding(padding).
    AddLine("Content with smart padding")
```

### SmartMargin
Adaptive margins for better spacing:

```go
margin := clime.SmartMargin()
// XS: 1 margin
// SM: 2 margin
// MD: 4 margin
// LG: 6 margin
// XL: 8 margin

box := clime.NewBox().
    WithMargin(margin).
    AddLine("Content with smart margins")
```

## Responsive Configuration

### Element-Specific Configuration
Define different configurations for each breakpoint:

```go
box := clime.NewBox().
    WithTitle("Multi-Breakpoint Box").
    WithResponsiveConfig(clime.ResponsiveConfig{
        XS: &clime.ElementConfig{
            Width:   30,
            Padding: 1,
            Compact: true,
            HideTitle: true,
        },
        SM: &clime.ElementConfig{
            Width:   50,
            Padding: 2,
            Compact: false,
        },
        MD: &clime.ElementConfig{
            Width:   70,
            Padding: 2,
            ShowBorder: true,
        },
        LG: &clime.ElementConfig{
            Width:   90,
            Padding: 3,
            ShowFull: true,
        },
        XL: &clime.ElementConfig{
            Width:   120,
            Padding: 3,
            ShowFull: true,
            Enhanced: true,
        },
    })
```

### Table Responsiveness
```go
table := clime.NewTable().
    AddColumn("ID").
    AddColumn("Name").
    AddColumn("Email").
    AddColumn("Status").
    AddColumn("Created").
    WithResponsiveConfig(clime.ResponsiveConfig{
        XS: &clime.ElementConfig{
            HideColumns: []int{0, 3, 4}, // Hide ID, Status, Created
            Compact:     true,
        },
        SM: &clime.ElementConfig{
            HideColumns: []int{0, 4}, // Hide ID, Created
        },
        MD: &clime.ElementConfig{
            HideColumns: []int{4}, // Hide Created only
        },
        LG: &clime.ElementConfig{
            // Show all columns
        },
        XL: &clime.ElementConfig{
            ShowFull: true,
            Enhanced: true,
        },
    })
```

## Utility Functions

### Optimal Column Calculation
```go
// Calculate optimal number of columns for given content width
columns := clime.GetOptimalColumns(contentWidth)
// XS: max 1 column
// SM: max 2 columns  
// MD: max 3 columns
// LG: max 4 columns
// XL: max 6 columns

// Use for layout decisions
if columns >= 3 {
    // Use multi-column layout
    displayMultiColumn(data, columns)
} else {
    // Use single column layout
    displaySingleColumn(data)
}
```

### Responsive Spacing
```go
// Get appropriate spacing for current terminal
lineSpacing := clime.GetResponsiveSpacing()
// XS: 0 extra lines
// SM: 1 extra line
// MD: 1 extra line  
// LG: 2 extra lines
// XL: 2 extra lines

for i := 0; i < lineSpacing; i++ {
    fmt.Println()
}
```

### Terminal Information
```go
terminal := clime.NewTerminal()
width := terminal.Width()
height := terminal.Height()
breakpoint := terminal.GetBreakpoint()

clime.InfoLine(fmt.Sprintf("Terminal: %dx%d (%s)", width, height, breakpoint))
```

## Advanced Responsive Patterns

### Adaptive Dashboard Layout
```go
func ShowDashboard(data []DashboardItem) {
    columns := clime.GetOptimalColumns(25) // Each item needs ~25 chars
    
    if columns == 1 {
        // Single column for very small screens
        for _, item := range data {
            clime.NewBox().
                WithSmartWidth(0.9).
                WithTitle(item.Title).
                AddLine(item.Value).
                Println()
        }
    } else {
        // Multi-column layout
        rows := make([][]DashboardItem, 0)
        for i := 0; i < len(data); i += columns {
            end := i + columns
            if end > len(data) {
                end = len(data)
            }
            rows = append(rows, data[i:end])
        }
        
        for _, row := range rows {
            boxes := make([]*clime.Box, len(row))
            for i, item := range row {
                boxes[i] = clime.NewBox().
                    WithTitle(item.Title).
                    AddLine(item.Value)
            }
            clime.PrintBoxesInRow(boxes...)
        }
    }
}
```

### Responsive Menu System
```go
func ShowMenu(options []string) {
    if clime.IsXS() {
        // Compact menu for very small screens
        for i, option := range options {
            clime.InfoLine(fmt.Sprintf("%d. %s", i+1, option))
        }
    } else if clime.IsMDOrLarger() {
        // Rich menu with descriptions
        table := clime.NewTable().
            AddColumn("Option").
            AddColumn("Description").
            WithBorder(true)
            
        for i, option := range options {
            table.AddRow(fmt.Sprintf("%d. %s", i+1, option), getDescription(option))
        }
        table.Print()
    } else {
        // Standard menu
        clime.NewBox().
            WithTitle("Menu").
            WithSmartWidth(0.8).
            AddLines(options).
            Println()
    }
}
```

### Conditional Feature Display
```go
func ShowApplicationStatus(status AppStatus) {
    // Always show basic status
    clime.SuccessLine(fmt.Sprintf("Status: %s", status.State))
    
    // Show detailed info only on larger screens
    if clime.IsMDOrLarger() {
        table := clime.NewTable().
            AddColumn("Metric").
            AddColumn("Value").
            AddRow("Uptime", status.Uptime).
            AddRow("Memory", status.Memory).
            AddRow("CPU", status.CPU)
        table.Print()
    }
    
    // Show advanced metrics only on very large screens
    if clime.IsXL() {
        clime.NewBox().
            WithTitle("Advanced Metrics").
            AddLine(fmt.Sprintf("Connections: %d", status.Connections)).
            AddLine(fmt.Sprintf("Requests/sec: %d", status.RequestsPerSec)).
            AddLine(fmt.Sprintf("Cache Hit Rate: %.1f%%", status.CacheHitRate)).
            Println()
    }
}
```

## Responsive Manager

### Manual Refresh
```go
// Get responsive manager instance
rm := clime.GetResponsiveManager()

// Refresh breakpoint (useful after terminal resize)
rm.RefreshBreakpoint()

// Get current breakpoint info
current := rm.GetCurrentBreakpoint()
clime.InfoLine(fmt.Sprintf("Current: %s (%d chars)", current.Name, current.Width))

// Check if breakpoint changed
if rm.HasBreakpointChanged() {
    clime.InfoLine("Terminal size changed, refreshing layout...")
    refreshLayout()
}
```

### Custom Breakpoint Handling
```go
// Set custom breakpoint thresholds
clime.SetCustomBreakpoints(clime.Breakpoints{
    XS: 40,   // 0-40 chars
    SM: 70,   // 41-70 chars  
    MD: 100,  // 71-100 chars
    LG: 140,  // 101-140 chars
    XL: 999,  // 141+ chars
})
```

## Best Practices

1. **Design Mobile-First**: Start with XS breakpoint and enhance for larger screens
2. **Test Different Sizes**: Regularly test your app at different terminal widths
3. **Use Smart Functions**: Prefer `SmartWidth()`, `SmartPadding()` over fixed values
4. **Progressive Enhancement**: Add features as screen size increases
5. **Maintain Functionality**: Ensure core features work at all breakpoints
6. **Consider Content Priority**: Show most important content on small screens first
7. **Use Consistent Patterns**: Apply responsive patterns consistently across your app

## Debugging Responsive Issues

### Show Breakpoint Info
```go
func ShowBreakpointDebug() {
    terminal := clime.NewTerminal()
    
    clime.NewBox().
        WithTitle("Responsive Debug Info").
        AddLine(fmt.Sprintf("Terminal Size: %dx%d", terminal.Width(), terminal.Height())).
        AddLine(fmt.Sprintf("Current Breakpoint: %s", terminal.GetBreakpointName())).
        AddLine(fmt.Sprintf("Smart Width (80%%): %d", clime.CalculateSmartWidth(0.8))).
        AddLine(fmt.Sprintf("Smart Padding: %d", clime.SmartPadding())).
        AddLine(fmt.Sprintf("Smart Margin: %d", clime.SmartMargin())).
        AddLine(fmt.Sprintf("Optimal Columns (20): %d", clime.GetOptimalColumns(20))).
        Println()
}
```

## Related Topics

- **[[Tables]]** - For responsive table layouts
- **[[Boxes]]** - For responsive containers
- **[[Progress Bars]]** - For responsive progress indicators
- **[[Terminal Utilities]]** - For terminal size detection 