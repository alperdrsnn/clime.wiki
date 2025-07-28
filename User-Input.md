# User Input

Interactive prompts and input validation for building conversational CLI applications.

## Basic Input

### Simple Text Input
```go
name, err := clime.Ask("What's your name?")
if err != nil {
    clime.ErrorLine("Input error:", err)
    return
}
clime.SuccessLine(fmt.Sprintf("Hello, %s!", name))
```

### Input with Default Value
```go
port, err := clime.AskWithDefault("Enter port:", "8080")
```

### Multi-line Input
```go
description, err := clime.AskMultiline("Enter description (Ctrl+D to finish):")
```

## Specialized Input Types

### Email Validation
```go
email, err := clime.AskEmail("Enter your email address:")
// Automatically validates email format
```

### Password Input (Masked)
```go
password, err := clime.AskPassword("Enter password:")
// Input is hidden with * characters
```

### Number Input
```go
age, err := clime.AskNumber("Enter your age:")
// Validates numeric input
```

### Confirmation Prompt
```go
confirmed, err := clime.AskConfirm("Are you sure?", true)
// Returns bool, default value shown in prompt
```

## Choice Selection

### Single Choice
```go
frameworks := []string{"React", "Vue", "Angular", "Svelte"}
choice, err := clime.AskChoice("Select framework:", frameworks...)
// Returns selected string and index
```

### Multi-Choice Selection
```go
languages := []string{"Go", "JavaScript", "Python", "Rust", "Java"}
choices, err := clime.AskMultiChoice("Select languages (space to toggle, enter to confirm):", languages...)
// Returns []string of selected options
```

### Choice with Custom Display
```go
options := []clime.ChoiceOption{
    {Value: "dev", Display: "🛠️  Development Environment"},
    {Value: "staging", Display: "🧪 Staging Environment"},
    {Value: "prod", Display: "🚀 Production Environment"},
}
choice, err := clime.AskChoiceWithOptions("Select environment:", options)
```

## Advanced Input Features

### Input Validation
```go
// Custom validation function
validateAge := func(input string) error {
    age, err := strconv.Atoi(input)
    if err != nil {
        return fmt.Errorf("please enter a valid number")
    }
    if age < 0 || age > 150 {
        return fmt.Errorf("age must be between 0 and 150")
    }
    return nil
}

age, err := clime.AskWithValidation("Enter your age:", validateAge)
```

### Required vs Optional Input
```go
// Required input (cannot be empty)
name, err := clime.AskRequired("Name (required):")

// Optional input (can be empty)
nickname, err := clime.AskOptional("Nickname (optional):")
```

### Input with Suggestions
```go
suggestions := []string{"apple", "banana", "cherry", "date", "elderberry"}
fruit, err := clime.AskWithSuggestions("Choose a fruit:", suggestions)
```

## Input Styling

### Colored Prompts
```go
// Custom prompt styling
name, err := clime.AskWithStyle("Enter name:", clime.InputStyle{
    PromptColor: clime.BlueColor,
    InputColor:  clime.WhiteColor,
    Prefix:     "➤ ",
})
```

### Themed Input
```go
// Use predefined input themes
clime.SetInputTheme(clime.InputThemeModern)
name, err := clime.Ask("Enter name:")
```

## Form-like Input

### Input Groups
```go
form := clime.NewInputForm()

name := form.AddInput("name", "Full Name:", clime.InputTypeText)
email := form.AddInput("email", "Email:", clime.InputTypeEmail)
age := form.AddInput("age", "Age:", clime.InputTypeNumber)
newsletter := form.AddInput("newsletter", "Subscribe to newsletter?", clime.InputTypeConfirm)

values, err := form.Run()
if err != nil {
    clime.ErrorLine("Form error:", err)
    return
}

// Access values
fmt.Printf("Name: %s\n", values["name"])
fmt.Printf("Email: %s\n", values["email"])
fmt.Printf("Age: %s\n", values["age"])
fmt.Printf("Newsletter: %s\n", values["newsletter"])
```

### Sequential Input
```go
user := struct {
    Name     string
    Email    string
    Age      int
    Confirmed bool
}{}

// Step by step input
user.Name, _ = clime.Ask("Enter your name:")
user.Email, _ = clime.AskEmail("Enter your email:")
ageStr, _ := clime.AskNumber("Enter your age:")
user.Age, _ = strconv.Atoi(ageStr)
user.Confirmed, _ = clime.AskConfirm("Confirm registration?", true)
```

## Error Handling

### Input Retry on Error
```go
var email string
var err error

for {
    email, err = clime.AskEmail("Enter valid email:")
    if err == nil {
        break
    }
    clime.ErrorLine("Invalid email format, please try again")
}
```

### Graceful Exit
```go
name, err := clime.Ask("Enter name (Ctrl+C to exit):")
if err != nil {
    if errors.Is(err, clime.ErrInterrupted) {
        clime.InfoLine("Operation cancelled by user")
        return
    }
    clime.ErrorLine("Input error:", err)
    return
}
```

## Navigation Controls

All choice inputs support keyboard navigation:

- **↑/↓ Arrow Keys**: Navigate up/down
- **Enter**: Select current option
- **Space**: Toggle selection (multi-choice)
- **Tab**: Auto-complete (when available)
- **Ctrl+C**: Cancel operation
- **Esc**: Clear current input

## Best Practices

1. **Use descriptive prompts** that clearly explain what's expected
2. **Provide default values** for common inputs
3. **Validate input early** to prevent errors downstream
4. **Use appropriate input types** for data validation
5. **Handle interrupts gracefully** (Ctrl+C)
6. **Provide clear error messages** for invalid input
7. **Use confirmation prompts** for destructive actions

![Interactive Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/interactive.gif)

## Related Topics

- **[[Autocomplete]]** - Smart input suggestions
- **[[Colors and Formatting]]** - For prompt styling
- **[[Validation]]** - Input validation patterns 