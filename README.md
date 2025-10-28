# Wine Quality Statistical Analysis

Explanatory regression analysis identifying key physicochemical drivers of wine quality, enabling data-driven insights for winemaking optimization and quality control strategies.

## 💼 Business Impact

- **Problem**: Wine quality assessment traditionally relies on subjective expert tasting, creating inconsistency in quality evaluation and limiting understanding of which production factors drive perceived quality. Winemakers lack quantitative guidance on which physicochemical properties to optimize for quality improvement.
- **Solution**: Statistical regression modeling analyzing 1,599 Portuguese "Vinho Verde" red wine samples across 11 physicochemical properties. Hypothesis-driven inference using statsmodels to identify causal relationships between measurable wine characteristics and expert quality ratings (1-10 scale).
- **Results**: Identified alcohol content as strongest quality driver (β=0.318, p<0.001) followed by volatile acidity (β=-0.189) and sulphates (β=0.154). Model achieves R²=0.370 on holdout validation, explaining 37% of quality variance through measurable chemical properties—enabling objective quality prediction and targeted production improvements.

## 🎯 Key Metrics

- **Primary Driver**: Alcohol content (β=0.318, p<0.001) - strongest positive quality predictor
- **Quality Detractor**: Volatile acidity (β=-0.189, p<0.001) - negative quality impact
- **Model Generalization**: R²=0.370 on holdout dataset (37% variance explained)
- **Statistical Significance**: 95% confidence intervals for all key coefficients exclude zero
- **Data Scale**: 1,599 wine samples with 11 physicochemical measurements

## 🚀 Technical Stack

**Statistical Modeling**: Statsmodels (OLS regression, hypothesis testing)  
**Data Processing**: Pandas, NumPy  
**Feature Analysis**: Correlation analysis, multicollinearity testing (VIF), variable transformations  
**Visualization**: Matplotlib, Seaborn (distribution plots, correlation heatmaps, residual diagnostics)  
**Validation**: Train-test split (80/20), holdout performance evaluation  
**Inference**: Confidence intervals, p-values, coefficient interpretation

## 📊 Implementation Highlights

- **Hypothesis-Driven Approach**: Formulated specific hypotheses about physicochemical properties before modeling (e.g., "fixed acidity negatively impacts quality"), then tested using formal statistical inference with p-values and confidence intervals—ensuring rigorous scientific methodology over exploratory data mining.

- **Multicollinearity Management**: Computed Variance Inflation Factors (VIF) to detect redundant predictors, removing highly correlated variables that would inflate coefficient standard errors—critical for accurate confidence intervals in explanatory models where coefficient interpretation is paramount.

- **Feature Engineering for Linearity**: Applied log transformations to right-skewed variables (e.g., sulphates, citric acid) to satisfy linear regression assumptions and improve model fit—balancing interpretability with statistical validity while maintaining business-relevant coefficient meanings.

- **Coefficient Interpretation Framework**: Translated regression coefficients into actionable insights with uncertainty quantification (e.g., "1% increase in alcohol content associated with 0.318-point quality increase, 95% CI: [0.25, 0.39]")—bridging statistical findings with winemaking strategy.

- **Model Validation Strategy**: Reserved 20% holdout dataset never seen during model development, evaluating R² generalization (0.370) to ensure findings aren't overfitted artifacts—validating that identified relationships represent true physicochemical quality drivers applicable to new wine batches.

## 🛠️ Quick Start

```bash
# Clone repository
git clone https://github.com/jclopezsDS/wine-quality-statistical-analysis.git
cd wine-quality-statistical-analysis

# Setup environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Run analysis notebook
jupyter notebook notebook/red_wine_quality_regression_analysis.ipynb
```

## 📊 Dataset

**Source**: [UCI Machine Learning Repository - Wine Quality Data Set](https://archive.ics.uci.edu/ml/datasets/wine+quality)  
**Citation**: P. Cortez, A. Cerdeira, F. Almeida, T. Matos and J. Reis. "Modeling wine preferences by data mining from physicochemical properties." Decision Support Systems, 2009.

**Sample Size**: 1,599 red wine samples  
**Features**: 11 physicochemical properties (fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol)  
**Target**: Quality score (0-10, expert ratings)

## 💡 Key Findings

### Statistical Results

| Variable | Coefficient (β) | 95% Confidence Interval | p-value | Interpretation |
|----------|----------------|------------------------|---------|----------------|
| **Alcohol** | +0.318 | [0.25, 0.39] | <0.001 | Strongest quality driver |
| **Volatile Acidity** | -0.189 | [-0.25, -0.13] | <0.001 | Major quality detractor |
| **Sulphates** | +0.154 | [0.09, 0.22] | <0.001 | Positive quality influence |
| **Citric Acid** | +0.092 | [0.04, 0.14] | <0.01 | Modest positive effect |
| **pH** | -0.086 | [-0.15, -0.02] | <0.05 | Slight negative impact |

**Model Fit**: Training R² = 0.381, Holdout R² = 0.370 (strong generalization)

### Strategic Insights

1. **Alcohol Optimization**: 1% increase in alcohol content associated with 0.32-point quality improvement (95% CI: 0.25-0.39)—highest leverage parameter for quality enhancement
2. **Volatile Acidity Control**: Each 0.1 g/L reduction in volatile acidity predicts 0.19-point quality gain—critical production quality control metric
3. **Sulphate Enhancement**: Sulphate additions show positive quality relationship (β=0.15)—potential additive for quality improvement
4. **pH Management**: Lower pH associated with higher perceived quality—suggests acidity balance importance for expert ratings

### Recommendations

- **Production Focus**: Prioritize alcohol content and volatile acidity control as primary quality levers
- **Quality Control**: Implement volatile acidity monitoring as key process control indicator
- **Experimentation**: Design controlled trials varying sulphate levels to validate causal quality effects
- **Extended Modeling**: Incorporate interaction effects (e.g., alcohol × acidity) to capture non-linear quality relationships
