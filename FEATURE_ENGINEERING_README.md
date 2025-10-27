# Feature Engineering Assistant for R

## Overview

An automated feature engineering toolkit for R that creates interaction, polynomial, and rolling window features, then ranks them by importance using univariate statistics and Random Forest. Supports both **regression** and **classification** tasks.

## Features

- **Automated Feature Generation**
  - 2-way interaction features for all numeric predictors
  - Polynomial features (degree 2-3) for numeric columns
  - Rolling window statistics (mean, sd, min, max)

- **Intelligent Importance Ranking**
  - Univariate metrics (correlation for regression, F-statistic for classification)
  - Random Forest feature importance (%IncMSE or MeanDecreaseGini)
  - Combined normalized scoring

- **Professional Visualizations**
  - Feature importance bar charts
  - Feature type distribution analysis
  - Correlation heatmaps for top features

## Installation

### Required Packages

```r
install.packages(c(
  "dplyr",
  "tidyr",
  "ggplot2",
  "randomForest",
  "caret",
  "zoo",
  "gridExtra"
))
```

### Load the Assistant

```r
source("feature_engineering_assistant.R")
```

## Quick Start

### Example 1: Regression Task

```r
# Generate synthetic regression data
synthetic <- generate_synthetic_data(
  n_rows = 500,
  n_numeric = 4,
  n_categorical = 1,
  task_type = "regression"
)

# Run feature engineering
results <- run_feature_engineering(
  data = synthetic$data,
  task_type = "regression",
  top_n_features = 20
)

# View top features
print(results$top_features)

# Display importance plot
print(results$plots$importance)
```

### Example 2: Classification Task

```r
# Generate synthetic classification data
synthetic <- generate_synthetic_data(
  n_rows = 500,
  n_numeric = 4,
  task_type = "classification"
)

# Run feature engineering
results <- run_feature_engineering(
  data = synthetic$data,
  task_type = "classification"
)

# View results
print(results$top_features)
print(results$plots$importance)
```

### Example 3: Custom Data

```r
# Your own dataset (must have 'target' column)
my_data <- read.csv("your_data.csv")

# Run feature engineering
results <- run_feature_engineering(
  data = my_data,
  polynomial_degree = 3,
  rolling_windows = c(3, 5, 10),
  top_n_features = 20
)

# Access engineered dataset
engineered_df <- results$engineered_data

# Get top features for modeling
top_feature_names <- results$top_features$feature[1:10]
modeling_data <- engineered_df[, c(top_feature_names, "target")]
```

## Function Reference

### Main Pipeline

#### `run_feature_engineering(data, ...)`

Complete end-to-end feature engineering pipeline.

**Parameters:**
- `data`: Data frame with `target` column
- `task_type`: "regression" or "classification" (auto-detected if NULL)
- `polynomial_degree`: Maximum polynomial degree (default: 3)
- `rolling_windows`: Vector of window sizes (default: c(3, 5, 10))
- `top_n_features`: Number of top features to highlight (default: 20)

**Returns:** List with:
- `engineered_data`: Data frame with all features
- `importance_scores`: Feature importance rankings
- `top_features`: Top N features
- `plots`: List of ggplot2 visualizations
- `summary`: Metadata and statistics

### Data Generation

#### `generate_synthetic_data(...)`

Create synthetic datasets for testing.

**Parameters:**
- `n_rows`: Number of observations (default: 1000)
- `n_numeric`: Number of numeric predictors (default: 5)
- `n_categorical`: Number of categorical predictors (default: 2)
- `task_type`: "regression" or "classification"
- `noise_level`: Noise to signal ratio 0-1 (default: 0.3)

**Returns:** List with `data`, `true_important_features`, and `task_type`

### Feature Engineering Functions

#### `create_interactions(data)`

Creates all 2-way interaction features for numeric columns.

**Example:**
```r
# Input: num_1, num_2, num_3
# Output: num_1_x_num_2, num_1_x_num_3, num_2_x_num_3
```

#### `create_polynomials(data, degree = 3)`

Creates polynomial features up to specified degree.

**Example:**
```r
# Input: age
# Output: age_poly2, age_poly3
```

#### `create_rolling_features(data, windows = c(3, 5, 10))`

Creates rolling window statistics.

**Example:**
```r
# Input: sales (row-ordered data)
# Output: sales_roll3_mean, sales_roll3_sd, sales_roll5_mean, ...
```

#### `engineer_features(data, ...)`

Orchestrates all feature engineering steps.

### Importance Calculation

#### `calculate_importance(data, task_type = NULL)`

Calculates feature importance using dual metrics.

**Regression metrics:**
- Correlation with target
- Random Forest %IncMSE

**Classification metrics:**
- ANOVA F-statistic
- Random Forest MeanDecreaseGini

**Returns:** Data frame with importance scores and feature types

#### `rank_features(importance_df, top_n = 20)`

Ranks and filters top N features by combined score.

### Visualization Functions

#### `plot_importance(importance_df, top_n = 20)`

Bar chart of top features colored by type.

#### `plot_feature_types(importance_df)`

Feature count and average importance by type.

#### `plot_correlation_matrix(data, importance_df, top_n = 15)`

Correlation heatmap for top features.

## Output Structure

### Results Object

```r
results <- run_feature_engineering(data)

# Access components:
results$engineered_data       # Full dataset with engineered features
results$importance_scores     # All features ranked by importance
results$top_features          # Top N features (filtered)
results$plots$importance      # Importance bar chart
results$plots$correlation     # Correlation heatmap
results$summary               # Metadata
```

### Importance Scores Data Frame

| Column | Description |
|--------|-------------|
| `feature` | Feature name |
| `correlation` / `f_statistic` | Univariate metric |
| `rf_importance` | Random Forest importance |
| `combined_score` | Normalized combined score (0-1) |
| `feature_type` | original, interaction, polynomial, rolling |

### Summary Object

```r
results$summary$task_type              # "regression" or "classification"
results$summary$n_original_features    # Original feature count
results$summary$n_engineered_features  # New features created
results$summary$n_total_features       # Total features
results$summary$top_feature            # Best performing feature
results$summary$feature_types          # Count by type
```

## Advanced Usage

### Custom Feature Engineering

```r
# Manual feature engineering
data_manual <- data %>%
  create_interactions() %>%
  create_polynomials(degree = 2) %>%
  create_rolling_features(windows = c(5, 10))

# Then calculate importance
importance <- calculate_importance(data_manual, task_type = "regression")
```

### Feature Selection for Modeling

```r
# Run feature engineering
results <- run_feature_engineering(my_data)

# Select top 15 features with combined score > 0.5
selected_features <- results$importance_scores %>%
  filter(combined_score > 0.5) %>%
  arrange(desc(combined_score)) %>%
  slice(1:15) %>%
  pull(feature)

# Create modeling dataset
modeling_data <- results$engineered_data %>%
  select(all_of(c(selected_features, "target"))) %>%
  na.omit()

# Train model
library(randomForest)
model <- randomForest(target ~ ., data = modeling_data)
```

### Export Results

```r
# Export top features to CSV
write.csv(results$top_features, "top_features.csv", row.names = FALSE)

# Export full engineered dataset
write.csv(results$engineered_data, "engineered_data.csv", row.names = FALSE)

# Save plots
ggsave("feature_importance.png", results$plots$importance, width = 10, height = 8)
ggsave("correlation_matrix.png", results$plots$correlation, width = 10, height = 8)
```

## Feature Naming Conventions

| Type | Example | Pattern |
|------|---------|---------|
| Original | `age` | original name |
| Interaction | `age_x_income` | `feature1_x_feature2` |
| Polynomial | `price_poly2` | `feature_polyDEGREE` |
| Rolling Mean | `sales_roll5_mean` | `feature_rollWINDOW_mean` |
| Rolling SD | `sales_roll5_sd` | `feature_rollWINDOW_sd` |
| Rolling Min | `sales_roll5_min` | `feature_rollWINDOW_min` |
| Rolling Max | `sales_roll5_max` | `feature_rollWINDOW_max` |

## Testing

Run comprehensive tests:

```r
source("test_feature_engineering.R")
run_all_tests()
```

Individual tests:
```r
test_regression()        # Test regression task
test_classification()    # Test classification task
test_feature_types()     # Test feature type creation
test_custom_data()       # Test with realistic data
test_visualizations()    # Test plotting functions
```

## Best Practices

1. **Data Preparation**
   - Ensure your target column is named `target`
   - Remove IDs and non-predictive columns
   - Handle missing values before feature engineering

2. **Feature Engineering**
   - Start with smaller polynomial degrees (2-3)
   - Use appropriate rolling windows for your data frequency
   - Monitor memory usage with large datasets

3. **Feature Selection**
   - Use combined_score > 0.5 as initial threshold
   - Check correlation matrix to avoid multicollinearity
   - Validate selected features with cross-validation

4. **Visualization**
   - Review feature type distribution
   - Investigate why certain feature types perform well
   - Look for patterns in correlation matrix

## Limitations

- **Rolling features** require row ordering to be meaningful (time series, sequential data)
- **Memory usage** can be high with many features (use `max_features` parameter in `calculate_importance`)
- **NA values** created by rolling windows reduce sample size
- **Categorical features** currently excluded from engineered features

## Troubleshooting

### "zoo package not installed"
```r
install.packages("zoo")
```

### "Not enough memory for Random Forest"
Reduce features used in RF:
```r
results <- run_feature_engineering(data, max_features = 50)
```

### "No numeric features found"
Ensure your dataset has numeric columns and target is properly formatted.

### Task type not detected correctly
Explicitly specify:
```r
results <- run_feature_engineering(data, task_type = "regression")
```

## Examples Gallery

See `test_feature_engineering.R` for complete working examples:

1. **Regression**: Predicting house prices with square footage, bedrooms, age
2. **Classification**: Binary classification with known interaction signal
3. **Time Series**: Sales prediction with rolling features
4. **Multi-feature**: High-dimensional feature engineering

## Citation

If you use this tool in your research, please cite:

```
Feature Engineering Assistant for R (2025)
Automated feature creation and importance ranking toolkit
```

## License

MIT License - Feel free to use and modify

## Contributing

Suggestions and improvements welcome! Key areas:

- Support for categorical feature engineering
- Additional importance metrics (SHAP, permutation importance)
- Automated feature selection algorithms
- Integration with caret/mlr3 workflows

---

**Version:** 1.0
**Last Updated:** 2025
**Requires:** R >= 3.6.0
