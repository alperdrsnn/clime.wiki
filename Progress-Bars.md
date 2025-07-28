# Progress Bars

Visual progress indicators for measurable operations with ETA and rate display.

## Basic Usage

### Simple Progress Bar
```go
bar := clime.NewProgressBar(100).
    WithLabel("Download").
    Start()

for i := 0; i <= 100; i += 5 {
    bar.Set(int64(i))
    bar.Print()
    time.Sleep(100 * time.Millisecond)
}
bar.Finish()
```

### Quick Progress
```go
// For simple progress tracking
clime.ShowProgress("Processing", 100, func(update func(int)) {
    for i := 0; i <= 100; i += 10 {
        update(i)
        time.Sleep(200 * time.Millisecond)
    }
})
```

## Customization

### Styles and Colors
```go
bar := clime.NewProgressBar(100).
    WithLabel("Processing").
    WithStyle(clime.ProgressStyleModern).
    WithColor(clime.GreenColor).
    WithFillColor(clime.BrightGreenColor).
    WithBackgroundColor(clime.BlackColor)
```

### Display Options
```go
bar := clime.NewProgressBar(100).
    WithLabel("Upload").
    ShowPercentage(true).
    ShowETA(true).
    ShowRate(true).
    ShowElapsed(true)
```

## Progress Bar Styles

| Style | Description | Appearance |
|-------|-------------|------------|
| `ProgressStyleModern` | Clean modern look | `█████████░` |
| `ProgressStyleArrow` | Arrow-based indicator | `>>>>>>>>-` |
| `ProgressStyleDots` | Dotted progress | `●●●●●○○○○○` |
| `ProgressStyleClassic` | Traditional bar | `########--` |

## Multi-Progress Bars

### Parallel Operations
```go
multiBar := clime.NewMultiBar()

bar1 := clime.NewProgressBar(100).WithLabel("Task 1")
bar2 := clime.NewProgressBar(80).WithLabel("Task 2")
bar3 := clime.NewProgressBar(150).WithLabel("Task 3")

multiBar.AddBar(bar1).AddBar(bar2).AddBar(bar3)

// Update in parallel
for i := 0; i <= 150; i++ {
    if i <= 100 {
        bar1.Set(int64(i))
    }
    if i <= 80 {
        bar2.Set(int64(i))
    }
    bar3.Set(int64(i))
    
    multiBar.Print()
    time.Sleep(50 * time.Millisecond)
}
```

## Advanced Features

### Custom Format
```go
bar := clime.NewProgressBar(100).
    WithCustomFormat("[{bar}] {percent}% | {current}/{total} | ETA: {eta}")
```

### Rate Display
```go
bar := clime.NewProgressBar(1000).
    WithLabel("Processing items").
    ShowRate(true).
    WithRateUnit("items/sec")
```

### Responsive Width
```go
bar := clime.NewProgressBar(100).
    WithSmartWidth(0.8).  // 80% of terminal width
    WithLabel("Responsive Progress")
```

![Progress Bars Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/progress_bars.gif)

## Best Practices

1. **Use meaningful labels** that describe the operation
2. **Show ETA for long operations** (> 10 seconds)
3. **Use appropriate units** for rate display
4. **Keep updates smooth** but not too frequent (every 50-100ms)
5. **Always call Finish()** when complete

## Related Topics

- **[[Spinners]]** - For unmeasurable progress
- **[[Responsive Design]]** - For adaptive sizing
- **[[Colors and Formatting]]** - For styling options 