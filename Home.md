# Clime 🎨 - Wiki

A beautiful and feature-rich Command Line Interface library for Go that makes building stunning terminal applications effortless.

[![Go Version](https://img.shields.io/badge/Go-1.21+-blue.svg)](https://golang.org/doc/install)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/Version-1.1.1-orange.svg)]()

## Welcome to Clime Documentation

This wiki provides comprehensive documentation for the Clime CLI library. Navigate through the sections below to explore all features and capabilities.

## 📚 Documentation Sections

### Getting Started
- **[[Installation]]** - How to install and set up Clime
- **[[Quick Start]]** - Your first Clime application in 5 minutes
- **[[Basic Examples]]** - Simple usage examples

### Core Features
- **[[Colors and Formatting]]** - Text styling, colors, and effects
- **[[Spinners]]** - Loading animations and indicators  
- **[[Progress Bars]]** - Single and multi-progress displays
- **[[Tables]]** - Data tables with styling and alignment
- **[[Boxes]]** - Decorative containers and borders
- **[[Banners]]** - Status messages and alerts
- **[[Charts]]** - ASCII charts and data visualization

### Interactive Components
- **[[User Input]]** - Text input, validation, and prompts
- **[[Autocomplete]]** - Smart suggestions and fuzzy matching
- **[[Menus and Selection]]** - Choice and multi-choice interfaces

### Advanced Features
- **[[Responsive Design]]** - Adaptive layouts for different terminal sizes
- **[[Themes]]** - Color themes and customization
- **[[Terminal Utilities]]** - Screen control and terminal management

### Reference
- **[[API Reference]]** - Complete function and method documentation
- **[[Configuration Options]]** - All customization options
- **[[Examples Gallery]]** - Complete example collection

### Development
- **[[Contributing]]** - How to contribute to Clime
- **[[Roadmap]]** - Planned features and improvements

## ✨ Key Features at a Glance

- 🎯 **Rich Terminal Components** - Spinners, progress bars, tables, boxes
- 🎨 **Full Color Support** - 16+ colors, styling, rainbow effects
- 🖥️ **Cross-Platform** - Windows, macOS, Linux support
- 📱 **Responsive Design** - Adapts to terminal size automatically  
- 🎛️ **Interactive Input** - Prompts, validation, autocomplete
- ⚡ **High Performance** - Optimized rendering and updates
- 🎪 **Theme System** - Predefined and custom color themes

## 🚀 Quick Example

```go
package main

import (
    "time"
    "github.com/alperdrsnn/clime"
)

func main() {
    clime.Header("Welcome to Clime!")
    
    spinner := clime.NewSpinner().
        WithMessage("Loading...").
        Start()
    time.Sleep(2 * time.Second)
    spinner.Success("Ready!")
    
    name, _ := clime.Ask("What's your name?")
    clime.SuccessLine(fmt.Sprintf("Hello, %s! 👋", name))
}
```

## 🔗 Quick Links

- [GitHub Repository](https://github.com/alperdrsnn/clime)
- [Go Package Documentation](https://pkg.go.dev/github.com/alperdrsnn/clime)
- [Issue Tracker](https://github.com/alperdrsnn/clime/issues)
- [Examples](https://github.com/alperdrsnn/clime/tree/main/examples)

---
*Last updated: Version 1.0.0*