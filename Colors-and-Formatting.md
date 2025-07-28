# Colors and Formatting

Clime provides a comprehensive color and text formatting system for beautiful terminal output.

## Basic Colors

### Standard Colors
```go
fmt.Println(clime.RedColor.Sprint("Red text"))
fmt.Println(clime.GreenColor.Sprint("Green text"))
fmt.Println(clime.BlueColor.Sprint("Blue text"))
fmt.Println(clime.YellowColor.Sprint("Yellow text"))
fmt.Println(clime.MagentaColor.Sprint("Magenta text"))
fmt.Println(clime.CyanColor.Sprint("Cyan text"))
fmt.Println(clime.WhiteColor.Sprint("White text"))
fmt.Println(clime.BlackColor.Sprint("Black text"))
```

### Bright Colors
```go
fmt.Println(clime.BrightRedColor.Sprint("Bright red"))
fmt.Println(clime.BrightGreenColor.Sprint("Bright green"))
fmt.Println(clime.BrightBlueColor.Sprint("Bright blue"))
// ... other bright colors
```

## Text Styling

### Basic Styles
```go
fmt.Println(clime.BoldColor.Sprint("Bold text"))
fmt.Println(clime.ItalicColor.Sprint("Italic text"))
fmt.Println(clime.UnderlineColor.Sprint("Underlined text"))
fmt.Println(clime.StrikethroughColor.Sprint("Strikethrough text"))
```

### Combined Styles
```go
// Bold + Color
boldRed := clime.BoldColor.Add(clime.RedColor)
fmt.Println(boldRed.Sprint("Bold red text"))

// Multiple styles
styledText := clime.BoldColor.Add(clime.UnderlineColor).Add(clime.BlueColor)
fmt.Println(styledText.Sprint("Bold, underlined, blue text"))
```

## Special Effects

### Rainbow Text
```go
fmt.Println(clime.Rainbow("This text has rainbow colors!"))
```

### Background Colors
```go
fmt.Println(clime.BgRedColor.Sprint("Red background"))
fmt.Println(clime.BgGreenColor.Sprint("Green background"))
fmt.Println(clime.BgBlueColor.Sprint("Blue background"))
```

## Semantic Colors

### Status Colors
```go
fmt.Println(clime.Success.Sprint("Success message"))
fmt.Println(clime.Warning.Sprint("Warning message"))
fmt.Println(clime.Error.Sprint("Error message"))
fmt.Println(clime.Info.Sprint("Info message"))
```

### Quick Status Functions
```go
clime.SuccessLine("Operation completed!")
clime.WarningLine("Check your configuration")
clime.ErrorLine("Something went wrong")
clime.InfoLine("Additional information")
```

## Color Palette Reference

| Color | Standard | Bright | Background |
|-------|----------|--------|------------|
| Red | `RedColor` | `BrightRedColor` | `BgRedColor` |
| Green | `GreenColor` | `BrightGreenColor` | `BgGreenColor` |
| Blue | `BlueColor` | `BrightBlueColor` | `BgBlueColor` |
| Yellow | `YellowColor` | `BrightYellowColor` | `BgYellowColor` |
| Magenta | `MagentaColor` | `BrightMagentaColor` | `BgMagentaColor` |
| Cyan | `CyanColor` | `BrightCyanColor` | `BgCyanColor` |
| White | `WhiteColor` | `BrightWhiteColor` | `BgWhiteColor` |
| Black | `BlackColor` | `BrightBlackColor` | `BgBlackColor` |

## Advanced Usage

### Custom Color Combinations
```go
// Create custom styled text
customStyle := clime.NewColorStyle().
    WithForeground(clime.BlueColor).
    WithBackground(clime.YellowColor).
    WithBold(true)

fmt.Println(customStyle.Sprint("Custom styled text"))
```

### Conditional Coloring
```go
func StatusMessage(status string, isError bool) {
    if isError {
        clime.ErrorLine(status)
    } else {
        clime.SuccessLine(status)
    }
}
```

![Colors and Formatting](https://github.com/alperdrsnn/clime/blob/main/examples/readme/colors-and-text-formatting.png)

## Best Practices

1. **Use semantic colors** for consistent meaning
2. **Don't overuse colors** - maintain readability
3. **Test in different terminals** for compatibility
4. **Use themes** for consistent color schemes
5. **Consider accessibility** when choosing color combinations

## Related Topics

- **[[Themes]]** - Predefined color schemes
- **[[Banners]]** - Styled status messages
- **[[Terminal Utilities]]** - Screen control functions 