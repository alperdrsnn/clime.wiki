# Themes

Consistent color schemes and styling for beautiful, cohesive CLI applications.

## Built-in Themes

### Available Themes
```go
// Set a predefined theme
clime.SetTheme(clime.ThemeDefault)    // Default blue theme
clime.SetTheme(clime.ThemeForest)     // Green nature theme  
clime.SetTheme(clime.ThemeOcean)      // Blue ocean theme
clime.SetTheme(clime.ThemeSunset)     // Orange/red sunset theme
clime.SetTheme(clime.ThemeNeon)       // Bright neon theme
clime.SetTheme(clime.ThemeMonochrome) // Black and white theme
```

### Theme Showcase
```go
func ShowThemeDemo() {
    themes := []clime.Theme{
        clime.ThemeDefault,
        clime.ThemeForest,
        clime.ThemeOcean,
        clime.ThemeSunset,
        clime.ThemeNeon,
        clime.ThemeMonochrome,
    }
    
    for _, theme := range themes {
        clime.SetTheme(theme)
        
        clime.Header(fmt.Sprintf("%s Theme", theme.Name))
        clime.SuccessLine("Success message")
        clime.WarningLine("Warning message")
        clime.ErrorLine("Error message")
        clime.InfoLine("Info message")
        
        clime.NewBox().
            WithTitle("Sample Box").
            AddLine("This box uses the current theme colors").
            Println()
            
        fmt.Println() // Spacing
    }
}
```

## Theme Components

### Theme Structure
```go
type Theme struct {
    Name        string
    Primary     Color   // Main brand color
    Secondary   Color   // Accent color
    Success     Color   // Success states
    Warning     Color   // Warning states
    Error       Color   // Error states
    Info        Color   // Information
    Text        Color   // Primary text
    Muted       Color   // Secondary text
    Border      Color   // Borders and lines
    Background  Color   // Background elements
}
```

### Accessing Theme Colors
```go
// Get current theme
theme := clime.GetCurrentTheme()

// Use theme colors
clime.PrintColored("Primary text", theme.Primary)
clime.PrintColored("Secondary text", theme.Secondary)

// Theme-aware components automatically use these colors
clime.SuccessLine("Uses theme.Success color")
clime.ErrorLine("Uses theme.Error color")
```

## Custom Themes

### Creating Custom Themes
```go
// Define custom theme
customTheme := clime.Theme{
    Name:       "MyCompany",
    Primary:    clime.Color{R: 0x1e, G: 0x40, B: 0xaf}, // Company blue
    Secondary:  clime.Color{R: 0xff, G: 0x6b, B: 0x35}, // Company orange
    Success:    clime.GreenColor,
    Warning:    clime.YellowColor,
    Error:      clime.RedColor,
    Info:       clime.BlueColor,
    Text:       clime.WhiteColor,
    Muted:      clime.BrightBlackColor,
    Border:     clime.CyanColor,
    Background: clime.BlackColor,
}

// Apply custom theme
clime.SetTheme(customTheme)
```

### RGB Color Support
```go
// Create colors from RGB values
brandBlue := clime.RGB(30, 64, 175)
brandOrange := clime.RGB(255, 107, 53)

// Create colors from hex
primaryColor := clime.Hex("#1e40af")
accentColor := clime.Hex("#ff6b35")

// Use in theme
theme := clime.Theme{
    Name:    "Brand",
    Primary: primaryColor,
    Secondary: accentColor,
    // ... other colors
}
```

### Theme Inheritance
```go
// Extend existing theme
oceanTheme := clime.GetTheme(clime.ThemeOcean)
customOcean := oceanTheme.Copy()
customOcean.Name = "Custom Ocean"
customOcean.Primary = clime.Hex("#0066cc")
customOcean.Secondary = clime.Hex("#00aaff")

clime.SetTheme(customOcean)
```

## Theme Configuration

### Global Theme Settings
```go
// Configure theme behavior
clime.ConfigureThemes(clime.ThemeConfig{
    AutoDetectTerminal: true,   // Adapt to terminal capabilities
    FallbackToBasic:   true,    // Use basic colors if RGB not supported
    EnableGradients:   true,    // Allow gradient effects
    PreserveDefault:   false,   // Override default system colors
})
```

### Theme Switching
```go
// Save and restore themes
originalTheme := clime.GetCurrentTheme()

// Temporarily switch theme
clime.SetTheme(clime.ThemeNeon)
// ... do themed work ...

// Restore original theme
clime.SetTheme(originalTheme)
```

### Theme Validation
```go
// Check if theme is valid for current terminal
if clime.IsThemeSupported(clime.ThemeNeon) {
    clime.SetTheme(clime.ThemeNeon)
} else {
    clime.InfoLine("Neon theme not supported, using default")
    clime.SetTheme(clime.ThemeDefault)
}
```

## Component Theming

### Theme-Aware Components
All Clime components automatically use theme colors:

```go
// These all use current theme colors
clime.SuccessLine("Themed success message")
clime.ErrorBanner("Themed error banner")

spinner := clime.NewSpinner().
    WithThemeColor(clime.ThemeColorPrimary).  // Use theme primary color
    Start()

box := clime.NewBox().
    WithThemeColors().  // Apply theme colors automatically
    WithTitle("Themed Box")

table := clime.NewTable().
    WithThemeColors().  // Headers use primary, borders use border color
    AddColumn("Name")
```

### Custom Component Theming
```go
// Apply theme colors to custom components
theme := clime.GetCurrentTheme()

customComponent := MyComponent{
    HeaderColor: theme.Primary,
    TextColor:   theme.Text,
    BorderColor: theme.Border,
    AccentColor: theme.Secondary,
}
```

## Theme Utilities

### Color Manipulation
```go
// Lighten/darken theme colors
lightPrimary := clime.Lighten(theme.Primary, 0.3)  // 30% lighter
darkPrimary := clime.Darken(theme.Primary, 0.2)    // 20% darker

// Create color variations
primaryShades := clime.CreateShades(theme.Primary, 5)  // 5 shades
complementary := clime.Complement(theme.Primary)       // Complementary color
```

### Theme Preview
```go
func PreviewTheme(theme clime.Theme) {
    clime.Header(fmt.Sprintf("Theme Preview: %s", theme.Name))
    
    // Color palette
    colors := map[string]clime.Color{
        "Primary":    theme.Primary,
        "Secondary":  theme.Secondary,
        "Success":    theme.Success,
        "Warning":    theme.Warning,
        "Error":      theme.Error,
        "Info":       theme.Info,
    }
    
    for name, color := range colors {
        clime.PrintColored(fmt.Sprintf("██ %s", name), color)
    }
    
    // Component examples
    clime.SuccessLine("Success message")
    clime.WarningLine("Warning message")
    clime.ErrorLine("Error message")
    clime.InfoLine("Info message")
    
    // Box example
    clime.NewBox().
        WithTitle("Sample Box").
        WithThemeColors().
        AddLine("This box demonstrates theme colors").
        Println()
}
```

## Real-World Examples

### Application Branding
```go
func SetupAppTheme() {
    // Create theme matching company brand
    companyTheme := clime.Theme{
        Name:       "Acme Corp",
        Primary:    clime.Hex("#2563eb"), // Company blue
        Secondary:  clime.Hex("#dc2626"), // Company red
        Success:    clime.Hex("#16a34a"),
        Warning:    clime.Hex("#ea580c"),
        Error:      clime.Hex("#dc2626"),
        Info:       clime.Hex("#2563eb"),
        Text:       clime.WhiteColor,
        Muted:      clime.Hex("#6b7280"),
        Border:     clime.Hex("#374151"),
        Background: clime.BlackColor,
    }
    
    clime.SetTheme(companyTheme)
    
    // All subsequent components use company colors
    clime.Header("Acme Corp CLI Tool")
    clime.InfoLine("Powered by consistent brand colors")
}
```

### Environment-Based Theming
```go
func SetEnvironmentTheme(env string) {
    switch env {
    case "development":
        clime.SetTheme(clime.ThemeForest)  // Green for dev
    case "staging":
        clime.SetTheme(clime.ThemeSunset)  // Orange for staging
    case "production":
        clime.SetTheme(clime.ThemeOcean)   // Blue for prod
    default:
        clime.SetTheme(clime.ThemeDefault)
    }
    
    clime.InfoLine(fmt.Sprintf("Environment: %s", env))
}
```

### Dark/Light Mode
```go
func ToggleThemeMode() {
    current := clime.GetCurrentTheme()
    
    if current.Name == "Dark" {
        // Switch to light theme
        lightTheme := clime.Theme{
            Name:       "Light",
            Primary:    clime.Hex("#2563eb"),
            Secondary:  clime.Hex("#7c3aed"),
            Success:    clime.Hex("#059669"),
            Warning:    clime.Hex("#d97706"),
            Error:      clime.Hex("#dc2626"),
            Info:       clime.Hex("#0891b2"),
            Text:       clime.BlackColor,
            Muted:      clime.Hex("#6b7280"),
            Border:     clime.Hex("#d1d5db"),
            Background: clime.WhiteColor,
        }
        clime.SetTheme(lightTheme)
    } else {
        // Switch to dark theme
        clime.SetTheme(clime.ThemeDefault)  // Default is dark
    }
}
```

## Best Practices

1. **Choose appropriate themes** for your application context
2. **Test themes** on different terminal types and backgrounds
3. **Provide theme options** for user preference
4. **Use semantic colors** (success, error, warning, info) consistently
5. **Consider accessibility** when choosing color combinations
6. **Brand consistently** across all CLI components
7. **Document theme usage** for team members

## Related Topics

- **[[Colors and Formatting]]** - For basic color usage
- **[[Configuration Options]]** - For theme configuration
- **[[Responsive Design]]** - For adaptive theming 