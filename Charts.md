# Charts

Simple ASCII charts and data visualization for terminal applications.

## Bar Charts

### Horizontal Bar Chart
```go
chart := clime.NewBarChart("Sales by Region").
    AddData("North", 85.5, clime.BlueColor).
    AddData("South", 72.3, clime.GreenColor).
    AddData("East", 91.2, clime.YellowColor).
    AddData("West", 68.7, clime.RedColor).
    AddData("Central", 79.4, clime.MagentaColor).
    SetHorizontal(true).
    SetShowValues(true)

chart.Println()
```

### Vertical Bar Chart
```go
chart := clime.NewBarChart("Monthly Revenue").
    AddData("Jan", 45000, clime.BlueColor).
    AddData("Feb", 52000, clime.GreenColor).
    AddData("Mar", 48000, clime.CyanColor).
    AddData("Apr", 61000, clime.YellowColor).
    AddData("May", 58000, clime.MagentaColor).
    SetHorizontal(false).
    SetShowValues(true).
    SetWidth(60)

chart.Println()
```

### Styled Bar Charts
```go
chart := clime.NewBarChart("Performance Metrics").
    AddData("CPU", 75, clime.GreenColor).
    AddData("Memory", 85, clime.YellowColor).
    AddData("Disk", 45, clime.BlueColor).
    AddData("Network", 92, clime.RedColor).
    SetStyle(clime.ChartStyleModern).
    SetShowValues(true).
    SetShowPercentage(true).
    SetMaxValue(100)

chart.Println()
```

## Line Charts

### Simple Line Chart
```go
chart := clime.NewLineChart("Temperature Over Time").
    AddPoint(0, 20).
    AddPoint(1, 22).
    AddPoint(2, 25).
    AddPoint(3, 23).
    AddPoint(4, 28).
    AddPoint(5, 30).
    AddPoint(6, 27).
    SetColor(clime.BlueColor).
    SetWidth(50).
    SetHeight(15)

chart.Println()
```

### Multi-Series Line Chart
```go
chart := clime.NewLineChart("Server Metrics").
    AddSeries("CPU", []float64{45, 52, 48, 61, 58, 55, 62}, clime.BlueColor).
    AddSeries("Memory", []float64{65, 68, 72, 69, 74, 71, 76}, clime.GreenColor).
    AddSeries("Disk", []float64{23, 25, 28, 31, 29, 33, 35}, clime.YellowColor).
    SetLegend(true).
    SetGrid(true)

chart.Println()
```

## Pie Charts

### Simple Pie Chart
```go
chart := clime.NewPieChart("Market Share").
    AddSlice("Product A", 35, clime.BlueColor).
    AddSlice("Product B", 28, clime.GreenColor).
    AddSlice("Product C", 22, clime.YellowColor).
    AddSlice("Others", 15, clime.RedColor).
    SetShowLabels(true).
    SetShowPercentages(true)

chart.Println()
```

## Histograms

### Data Distribution
```go
data := []float64{23, 45, 56, 78, 32, 67, 89, 12, 43, 65, 87, 34, 56, 78, 90}

chart := clime.NewHistogram("Data Distribution").
    SetData(data).
    SetBins(5).
    SetColor(clime.CyanColor).
    SetShowValues(true)

chart.Println()
```

## Sparklines

### Inline Metrics
```go
// Compact sparklines for dashboard
cpuData := []float64{45, 52, 48, 61, 58, 55, 62, 59, 64, 60}
memoryData := []float64{65, 68, 72, 69, 74, 71, 76, 73, 78, 75}

cpuSpark := clime.NewSparkline(cpuData, clime.BlueColor)
memorySpark := clime.NewSparkline(memoryData, clime.GreenColor)

fmt.Printf("CPU:    %s %d%%\n", cpuSpark.String(), int(cpuData[len(cpuData)-1]))
fmt.Printf("Memory: %s %d%%\n", memorySpark.String(), int(memoryData[len(memoryData)-1]))
```

## Chart Styling

### Chart Styles
```go
// Available chart styles
chart.SetStyle(clime.ChartStyleDefault)  // Standard ASCII
chart.SetStyle(clime.ChartStyleModern)   // Unicode box drawing
chart.SetStyle(clime.ChartStyleMinimal) // Clean, minimal style
chart.SetStyle(clime.ChartStyleBlocks)  // Block characters
```

### Custom Styling
```go
chart := clime.NewBarChart("Custom Styled Chart").
    SetStyle(clime.ChartStyle{
        BarChar:    "█",
        EmptyChar:  "░",
        BorderChar: "│",
        CornerChar: "┌",
    }).
    SetBorderColor(clime.CyanColor).
    SetLabelColor(clime.WhiteColor).
    SetValueColor(clime.YellowColor)
```

## Real-World Examples

### System Monitor Dashboard
```go
func ShowSystemDashboard() {
    clime.Header("System Monitor Dashboard")
    
    // CPU Usage Bar Chart
    cpuChart := clime.NewBarChart("CPU Usage by Core").
        AddData("Core 1", 45, clime.BlueColor).
        AddData("Core 2", 62, clime.GreenColor).
        AddData("Core 3", 38, clime.CyanColor).
        AddData("Core 4", 71, clime.YellowColor).
        SetHorizontal(true).
        SetShowValues(true).
        SetMaxValue(100)
    
    cpuChart.Println()
    
    // Memory Usage Pie Chart
    memChart := clime.NewPieChart("Memory Usage").
        AddSlice("Used", 6.2, clime.RedColor).
        AddSlice("Cached", 2.1, clime.YellowColor).
        AddSlice("Free", 7.7, clime.GreenColor).
        SetShowLabels(true).
        SetShowPercentages(true)
    
    memChart.Println()
    
    // Network Traffic Line Chart
    netChart := clime.NewLineChart("Network Traffic (MB/s)").
        AddSeries("In", []float64{12, 15, 18, 22, 19, 24, 21}, clime.GreenColor).
        AddSeries("Out", []float64{8, 11, 14, 16, 13, 18, 15}, clime.RedColor).
        SetLegend(true).
        SetGrid(true)
    
    netChart.Println()
}
```

### Sales Analytics
```go
func ShowSalesAnalytics(data SalesData) {
    // Monthly sales bar chart
    salesChart := clime.NewBarChart("Monthly Sales ($K)").
        SetHorizontal(false).
        SetShowValues(true).
        SetWidth(80)
    
    for month, amount := range data.MonthlySales {
        color := clime.GreenColor
        if amount < data.Target {
            color = clime.RedColor
        }
        salesChart.AddData(month, amount, color)
    }
    
    salesChart.Println()
    
    // Product performance pie chart
    productChart := clime.NewPieChart("Revenue by Product").
        SetShowLabels(true).
        SetShowPercentages(true)
    
    colors := []clime.Color{clime.BlueColor, clime.GreenColor, clime.YellowColor, clime.MagentaColor}
    for i, product := range data.Products {
        productChart.AddSlice(product.Name, product.Revenue, colors[i%len(colors)])
    }
    
    productChart.Println()
}
```

### Performance Metrics
```go
func ShowPerformanceMetrics() {
    // Response time histogram
    responseTimes := []float64{120, 130, 125, 140, 135, 128, 145, 132, 138, 142}
    
    histogram := clime.NewHistogram("Response Time Distribution (ms)").
        SetData(responseTimes).
        SetBins(5).
        SetColor(clime.BlueColor).
        SetShowValues(true)
    
    histogram.Println()
    
    // Sparklines for real-time metrics
    clime.InfoLine("Real-time Metrics:")
    
    cpuData := []float64{45, 48, 52, 49, 55, 53, 58, 56, 62, 59}
    memData := []float64{65, 67, 69, 71, 68, 73, 75, 72, 77, 74}
    diskData := []float64{23, 25, 22, 28, 26, 31, 29, 33, 30, 35}
    
    fmt.Printf("CPU:  %s %d%%\n", clime.NewSparkline(cpuData, clime.BlueColor), int(cpuData[len(cpuData)-1]))
    fmt.Printf("RAM:  %s %d%%\n", clime.NewSparkline(memData, clime.GreenColor), int(memData[len(memData)-1]))
    fmt.Printf("Disk: %s %d%%\n", clime.NewSparkline(diskData, clime.YellowColor), int(diskData[len(diskData)-1]))
}
```

## Advanced Features

### Responsive Charts
```go
chart := clime.NewBarChart("Responsive Chart").
    WithResponsiveConfig(clime.ResponsiveConfig{
        XS: &clime.ElementConfig{Width: 30, Compact: true},
        SM: &clime.ElementConfig{Width: 50},
        MD: &clime.ElementConfig{Width: 70, ShowValues: true},
        LG: &clime.ElementConfig{Width: 90, ShowFull: true},
    })
```

### Animated Charts
```go
func ShowAnimatedChart() {
    chart := clime.NewBarChart("Live Data")
    
    for i := 0; i < 10; i++ {
        chart.Clear()
        
        // Update data
        for j := 0; j < 5; j++ {
            value := rand.Float64() * 100
            chart.UpdateData(j, value)
        }
        
        chart.Print()
        time.Sleep(500 * time.Millisecond)
    }
}
```

![Charts Demo](https://github.com/alperdrsnn/clime/blob/main/examples/readme/charts.png)

## Best Practices

1. **Choose appropriate chart types** for your data
2. **Use meaningful titles and labels**
3. **Select contrasting colors** for visibility
4. **Keep charts simple and readable**
5. **Consider terminal size** when designing charts
6. **Use consistent color schemes** across related charts
7. **Provide context and units** for data values

## Related Topics

- **[[Colors and Formatting]]** - For chart styling
- **[[Responsive Design]]** - For adaptive chart sizing
- **[[Themes]]** - For consistent chart theming
- **[[Tables]]** - For tabular data display 