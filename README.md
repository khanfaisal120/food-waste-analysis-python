# Food Inventory, Demand & Waste Intelligence

An end-to-end exploratory data analysis (EDA) project examining food inventory, sales, demand and waste patterns across 8,000 commercial food inventory records.

The project investigates spoilage and waste drivers, demand–supply mismatches, promotional periods, differences across business types and food categories, and opportunities to improve inventory planning and food waste reduction.

## Project Objectives

- Understand the structure and quality of the food-waste dataset.
- Clean and prepare the data while documenting preprocessing decisions.
- Examine waste levels, waste reasons, business differences and inventory patterns.
- Explore relationships between purchases, sales, remaining stock, demand and waste.
- Communicate findings through Python visualisations.
- Translate analytical observations into practical recommendations.

## Dataset

**File:** `food_waste_dataset.csv`  
**Records:** 8,000  
**Columns:** 16

The dataset contains food inventory records with fields covering inventory identifiers, dates, business types, food categories, purchase and sales quantities, remaining stock, waste quantities, operating conditions, promotions, donation activity and waste levels/reasons.

## Technology Stack

- **Python 3** – analysis and programming
- **Pandas** – data cleaning, manipulation and aggregation
- **NumPy** – numerical computing
- **Matplotlib** – data visualisation
- **Seaborn** – statistical visualisation
- **Jupyter Notebook** – interactive analysis

## Repository Structure

```text
food-inventory-demand-waste-analysis/
├── Food_Waste_Analysis.ipynb
├── food_waste_dataset.csv
└── README.md
```

## Analytical Roadmap

The notebook follows this workflow:

1. Project introduction and analytical roadmap
2. Dataset understanding and schema audit
3. Data cleaning, validation and feature engineering
4. Formulation of business and analytical questions
5. Exploratory data analysis (EDA) and visualisation
6. Key findings and executive summary
7. Overall conclusion
8. Limitations and future scope

## Questions Explored

The analysis addresses 15 questions grouped into four themes:

### 1. Food Waste Magnitude, Distribution & Trends
- Which food categories have the highest total and average food waste?
- Which waste levels (Low, Medium, High) occur most frequently?
- How does total food waste change across months?

### 2. Food Waste Drivers & Operational Factors
- What are the most common recorded reasons for food waste?
- Does an active promotion influence average food waste?
- How does average waste vary across weather conditions?
- Which waste reasons have the highest average waste quantity?

### 3. Waste Category & Business-Level Comparisons
- Which business types generate the highest total food waste?
- How does waste compare with units sold across food categories?
- What is the average waste for each business type and food category?
- What are the most common waste reasons within each business type?

### 4. Food Inventory, Promotions & Demand Alignment
- How are purchase quantity, units sold, remaining stock and waste related?
- Does an active promotion reduce remaining stock?
- How do daily customer demand and actual units sold compare across food categories?
- Does inventory movement differ between weekdays and weekends?

## Selected Findings

The notebook reports the following key observations:

- Prepared Food recorded the highest total waste, at **13,362 units**.
- Supermarkets accounted for the highest share of total waste among business types, at **46%**.
- Overproduction had the highest average waste, at **19.50 units per record**.
- Remaining stock and waste showed a strong positive correlation of **0.94**.
- The notebook's promotional-period comparison reported **17.8%** of food waste during promotional periods and **82.2%** during non-promotional periods.

These are descriptive findings from the dataset and should not be interpreted as proof of causation.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/food-inventory-demand-waste-analysis.git
cd food-inventory-demand-waste-analysis
```

Replace `<your-username>` with your GitHub username.

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Open the notebook

Open `Food_Waste_Analysis.ipynb` and run the cells in sequence. Keep `food_waste_dataset.csv` in the same folder as the notebook so the dataset path resolves correctly.

## Recommendations Highlighted by the Analysis

- Improve demand forecasting and adjust food preparation quantities.
- Monitor remaining stock, expiry dates and short-shelf-life items.
- Review purchasing and inventory practices in high-waste categories and businesses.
- Track promotional performance and donated food quantities.

## Limitations & Future Scope

The project is primarily descriptive and exploratory. Relationships observed in the dataset do not by themselves establish cause and effect. Further work could include:

- Building demand-forecasting models.
- Developing a food-waste risk classification model.
- Creating an interactive Power BI dashboard.
- Evaluating inventory optimisation strategies.
- Measuring the impact of promotions and donation practices over time.

## Author

**Faisal Khan**  
Aspiring Data Analyst | Data Science & Analytics

---

If you find this project useful, feel free to ⭐ the repository.

