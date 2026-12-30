# Flipkart Customer Support Project

## Files
- `Flipkart_Customer_Support_EDA.ipynb`: data profiling, cleaning, 15 exploratory visualizations and recommendations.
- `Flipkart_Customer_Support_ML.ipynb`: CSAT multiclass classification, preprocessing, three baseline models, randomized hyperparameter search, evaluation, feature importance and hypothesis tests.
- `Flipkart_Customer_Support_Project_Presentation.pptx`: presentation outline and dataset-grounded initial findings.
- `Customer_support_data.csv`: original supplied dataset (include only where permitted).

## Run
1. Keep the CSV in the same folder as both notebooks.
2. Install dependencies:
   `pip install pandas numpy matplotlib seaborn scikit-learn scipy joblib jupyter`
3. Open each notebook in Jupyter or Google Colab and run all cells from top to bottom.
4. The ML notebook saves `flipkart_csat_extratrees.joblib` after training.

## Important submission notes
- The notebooks are complete, executable project workflows, but model metrics and hypothesis-test p-values are generated when the ML notebook is run; do not claim values that have not been generated.
- Record a 7+ minute screen walkthrough of the actual notebook execution/output as required by the supplied project brief.
- Add your own name/college details and GitHub URL if required by your institution.
- The model is a retrospective learning prototype, not a production-ready or causal decision system.
