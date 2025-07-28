# Autocomplete

Smart input suggestions with fuzzy matching and keyboard navigation.

## Basic Autocomplete

### Simple Autocomplete
```go
options := []string{"apple", "banana", "cherry", "date", "elderberry"}
choice, err := clime.AskWithOptions("Choose a fruit:", options)
```

### Fuzzy Matching
```go
// Supports partial matches and typos
fruits := []string{"apple", "apricot", "banana", "blueberry", "cherry"}
choice, err := clime.AutoComplete(clime.AutoCompleteConfig{
    Label:      "Choose a fruit:",
    Options:    fruits,
    FuzzyMatch: true,
    MaxResults: 5,
})
```

## Advanced Configuration

### Custom Autocomplete
```go
config := clime.AutoCompleteConfig{
    Label:           "Select command:",
    Options:         []string{"start", "stop", "restart", "status", "deploy"},
    FuzzyMatch:      true,
    MaxResults:      10,
    MinChars:        2,           // Start suggesting after 2 characters
    CaseSensitive:   false,
    ShowDescription: true,
    Placeholder:     "Type to search...",
}

choice, err := clime.AutoComplete(config)
```

### Options with Descriptions
```go
options := []clime.AutoCompleteOption{
    {Value: "start", Description: "Start the application server"},
    {Value: "stop", Description: "Stop the running server"},
    {Value: "restart", Description: "Restart the application"},
    {Value: "status", Description: "Show server status"},
    {Value: "deploy", Description: "Deploy to production"},
}

config := clime.AutoCompleteConfig{
    Label:           "Select command:",
    OptionsWithDesc: options,
    ShowDescription: true,
    FuzzyMatch:      true,
}

choice, err := clime.AutoComplete(config)
```

## Dynamic Autocomplete

### File Path Completion
```go
// Built-in file path autocomplete
filePath, err := clime.AskFilePath("Select file:")

// Directory only
dirPath, err := clime.AskDirectoryPath("Select directory:")
```

### API-based Suggestions
```go
// Custom suggestion provider
func gitBranchProvider(input string) []string {
    // This would call git to get actual branches
    branches := []string{"main", "develop", "feature/auth", "hotfix/bug-123"}
    
    // Filter based on input
    var matches []string
    for _, branch := range branches {
        if strings.Contains(strings.ToLower(branch), strings.ToLower(input)) {
            matches = append(matches, branch)
        }
    }
    return matches
}

branch, err := clime.AutoCompleteWithProvider(clime.AutoCompleteProviderConfig{
    Label:    "Select branch:",
    Provider: gitBranchProvider,
    MinChars: 1,
})
```

### Database Suggestions
```go
func userProvider(input string) []clime.AutoCompleteOption {
    // This would query your database
    users := queryUsers(input) // Returns []User
    
    var options []clime.AutoCompleteOption
    for _, user := range users {
        options = append(options, clime.AutoCompleteOption{
            Value:       user.ID,
            Display:     user.Name,
            Description: user.Email,
        })
    }
    return options
}

userID, err := clime.AutoCompleteWithDescProvider(clime.AutoCompleteProviderConfig{
    Label:           "Select user:",
    ProviderWithDesc: userProvider,
    MinChars:        2,
    MaxResults:      10,
})
```

## Keyboard Navigation

### Navigation Controls
- **↑/↓ Arrow Keys**: Navigate through suggestions
- **Tab**: Accept highlighted suggestion
- **Enter**: Accept current input or highlighted suggestion
- **Esc**: Clear input and start over
- **Ctrl+C**: Cancel operation

### Custom Key Bindings
```go
config := clime.AutoCompleteConfig{
    Label:   "Select option:",
    Options: options,
    KeyBindings: clime.AutoCompleteKeys{
        Accept:     []string{"Tab", "Enter"},
        Cancel:     []string{"Esc", "Ctrl+C"},
        Clear:      []string{"Ctrl+U"},
        Navigate:   []string{"Up", "Down", "Ctrl+P", "Ctrl+N"},
    },
}
```

## Styling and Theming

### Custom Colors
```go
config := clime.AutoCompleteConfig{
    Label:   "Choose option:",
    Options: options,
    Style: clime.AutoCompleteStyle{
        PromptColor:      clime.BlueColor,
        InputColor:       clime.WhiteColor,
        SuggestionColor:  clime.BrightBlackColor,
        HighlightColor:   clime.CyanColor,
        DescriptionColor: clime.YellowColor,
        MatchColor:       clime.BoldColor.Add(clime.GreenColor),
    },
}
```

### Display Options
```go
config := clime.AutoCompleteConfig{
    Label:         "Select:",
    Options:       options,
    MaxDisplay:    5,               // Show max 5 suggestions
    ShowMatches:   true,            // Highlight matching characters
    ShowNumbers:   true,            // Show numbers (1-5) for quick selection
    ShowIcons:     true,            // Show type icons
    Compact:       false,           // Use single-line vs multi-line display
}
```

## Real-World Examples

### Git Command Helper
```go
func GitCommandAutocomplete() {
    commands := []clime.AutoCompleteOption{
        {Value: "git add .", Description: "Stage all changes"},
        {Value: "git commit -m", Description: "Commit with message"},
        {Value: "git push origin", Description: "Push to origin"},
        {Value: "git pull origin", Description: "Pull from origin"},
        {Value: "git branch", Description: "List branches"},
        {Value: "git checkout", Description: "Switch branch"},
        {Value: "git status", Description: "Show status"},
    }
    
    command, err := clime.AutoComplete(clime.AutoCompleteConfig{
        Label:           "Git command:",
        OptionsWithDesc: commands,
        FuzzyMatch:      true,
        ShowDescription: true,
        Placeholder:     "Type git command...",
    })
    
    if err == nil {
        clime.InfoLine(fmt.Sprintf("Executing: %s", command))
    }
}
```

### Environment Configuration
```go
func SelectEnvironment() {
    environments := []clime.AutoCompleteOption{
        {Value: "local", Description: "Local development", Icon: "💻"},
        {Value: "dev", Description: "Development server", Icon: "🛠️"},
        {Value: "staging", Description: "Staging environment", Icon: "🧪"},
        {Value: "prod", Description: "Production environment", Icon: "🚀"},
    }
    
    env, err := clime.AutoComplete(clime.AutoCompleteConfig{
        Label:           "Select environment:",
        OptionsWithDesc: environments,
        ShowIcons:       true,
        ShowDescription: true,
    })
    
    if err == nil {
        clime.SuccessLine(fmt.Sprintf("Selected environment: %s", env))
    }
}
```

### Package Manager
```go
func InstallPackage() {
    // This would typically fetch from package registry
    packages := []clime.AutoCompleteOption{
        {Value: "express", Description: "Fast web framework for Node.js"},
        {Value: "react", Description: "JavaScript library for building UIs"},
        {Value: "lodash", Description: "Utility library for JavaScript"},
        {Value: "axios", Description: "Promise-based HTTP client"},
    }
    
    pkg, err := clime.AutoComplete(clime.AutoCompleteConfig{
        Label:           "Install package:",
        OptionsWithDesc: packages,
        FuzzyMatch:      true,
        MinChars:        2,
        Placeholder:     "Search packages...",
    })
    
    if err == nil {
        clime.InfoLine(fmt.Sprintf("Installing %s...", pkg))
    }
}
```

## Performance Tips

1. **Use MinChars** to avoid suggestions on very short input
2. **Limit MaxResults** for large datasets
3. **Implement caching** for API-based providers
4. **Use debouncing** for expensive suggestion calculations
5. **Preload common suggestions** for better responsiveness

## Best Practices

1. **Provide meaningful descriptions** for complex options
2. **Use fuzzy matching** for better user experience
3. **Keep suggestion lists manageable** (5-10 items)
4. **Show progress indicators** for slow suggestion loading
5. **Handle empty results gracefully**
6. **Use consistent styling** across your application

## Related Topics

- **[[User Input]]** - Basic input handling
- **[[Colors and Formatting]]** - For styling options
- **[[Themes]]** - For consistent theming 