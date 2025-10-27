# Feature Engineering Assistant - Quick Reference Card

## Setup (One-time)

```r
# Install packages
install.packages(c("dplyr", "tidyr", "ggplot2", "randomForest",
                   "caret", "zoo", "gridExtra"))

# Load assistant
source("feature_engineering_assistant.R")
```

## Quick Start (3 Steps)

```r
# 1. Load your data (must have 'target' column)
my_data <- read.csv("data.csv")

# 2. Run feature engineering
results <- run_feature_engineering(my_data)

# 3. Get top features
top_features <- results$top_features$feature[1:10]
```

## Common Workflows

### Regression Task

```r
# Automatic
results <- run_feature_engineering(data, task_type = "regression")

# Manual control
results <- run_feature_engineering(
  data,
  task_type = "regression",
  polynomial_degree = 2,      # Lower for less complexity
  rolling_windows = c(3, 5),  # Smaller windows
  top_n_features = 15         # Show top 15
)
```

### Classification Task

```r
results <- run_feature_engineering(data, task_type = "classification")
```

### Select Best Features for Modeling

```r
# Top 10 features
selected <- results$top_features$feature[1:10]

# Or filter by score
selected <- results$importance_scores %>%
  filter(combined_score > 0.5) %>%
  pull(feature)

# Create modeling dataset
model_data <- results$engineered_data %>%
  select(all_of(c(selected, "target"))) %>%
  na.omit()
```

## Key Functions

| Function | Purpose | Usage |
|----------|---------|-------|
| `run_feature_engineering()` | Complete pipeline | `results <- run_feature_engineering(data)` |
| `generate_synthetic_data()` | Test data | `data <- generate_synthetic_data(n_rows=500)$data` |
| `engineer_features()` | Feature creation only | `data_eng <- engineer_features(data)` |
| `calculate_importance()` | Importance only | `imp <- calculate_importance(data)` |

## Accessing Results

```r
results$engineered_data      # Full dataset with new features
results$importance_scores    # All feature rankings
results$top_features         # Top N features
results$plots$importance     # Importance bar chart
results$plots$correlation    # Correlation heatmap
results$summary              # Statistics
```

## Feature Types

- **Original**: Your input features
- **Interaction**: `feature1_x_feature2` (all 2-way combinations)
- **Polynomial**: `feature_poly2`, `feature_poly3` (squared, cubed)
- **Rolling**: `feature_roll5_mean` (window statistics)

## Visualization

```r
# Show importance plot
print(results$plots$importance)

# Show correlation
print(results$plots$correlation)

# Save plots
ggsave("importance.png", results$plots$importance, width=10, height=8)
```

## Export

```r
# Export top features
write.csv(results$top_features, "top_features.csv", row.names=FALSE)

# Export engineered data
write.csv(results$engineered_data, "engineered_data.csv", row.names=FALSE)
```

## Common Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `task_type` | Auto-detect | "regression" or "classification" |
| `polynomial_degree` | 3 | Maximum polynomial degree (2-4) |
| `rolling_windows` | c(3,5,10) | Window sizes for rolling features |
| `top_n_features` | 20 | Number of features to highlight |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "zoo package not installed" | `install.packages("zoo")` |
| Too slow with many features | Use smaller `polynomial_degree`, fewer `rolling_windows` |
| Out of memory | Reduce features: `calculate_importance(data, max_features=50)` |
| Wrong task detected | Specify: `task_type = "regression"` |
| Too many NA values | Use smaller rolling windows or remove rolling features |

## Examples

```r
# Test with synthetic data
source("test_feature_engineering.R")
run_all_tests()

# Complete workflows
source("workflow_example.R")
workflow_house_prices()        # Regression
workflow_customer_churn()      # Classification
workflow_comparison()          # Before/after comparison
```

## Feature Selection Strategy

1. **Quick**: Use top N by combined score
   ```r
   top_10 <- results$top_features$feature[1:10]
   ```

2. **Threshold**: Filter by minimum score
   ```r
   selected <- results$importance_scores %>%
     filter(combined_score > 0.5) %>%
     pull(feature)
   ```

3. **By Type**: Prefer certain types
   ```r
   selected <- results$importance_scores %>%
     filter(feature_type %in% c("original", "interaction")) %>%
     arrange(desc(combined_score)) %>%
     slice(1:15) %>%
     pull(feature)
   ```

4. **Low Correlation**: Avoid redundancy
   ```r
   # Use correlation plot to identify clusters
   # Select one representative from each cluster
   ```

## Complete Example

```r
# 1. Setup
library(randomForest)
source("feature_engineering_assistant.R")

# 2. Load data
data <- read.csv("my_data.csv")

# 3. Feature engineering
results <- run_feature_engineering(
  data,
  task_type = "regression",
  top_n_features = 15
)

# 4. Select features
selected <- results$top_features$feature[1:10]

# 5. Prepare modeling data
model_data <- results$engineered_data %>%
  select(all_of(c(selected, "target"))) %>%
  na.omit()

# 6. Train/test split
set.seed(42)
train_idx <- sample(1:nrow(model_data), 0.75 * nrow(model_data))
train <- model_data[train_idx, ]
test <- model_data[-train_idx, ]

# 7. Train model
model <- randomForest(target ~ ., data = train)

# 8. Evaluate
predictions <- predict(model, test)
rmse <- sqrt(mean((predictions - test$target)^2))
print(paste("RMSE:", round(rmse, 4)))

# 9. Save results
write.csv(results$top_features, "results.csv")
ggsave("importance.png", results$plots$importance)
```

## Tips

✓ **Start simple**: Use defaults first, then customize
✓ **Check plots**: Visual inspection reveals patterns
✓ **Validate**: Always test on holdout data
✓ **Compare**: Run with/without feature engineering
✓ **Document**: Save top features for reproducibility
✓ **Iterate**: Try different polynomial degrees and windows

---

**Full Documentation**: See `FEATURE_ENGINEERING_README.md`
**Tests**: Run `test_feature_engineering.R`
**Workflows**: See `workflow_example.R`
