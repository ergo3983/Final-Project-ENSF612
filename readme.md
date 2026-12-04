# ENSF612 Final Project - Instacart Kaggle Dataset

Grocery purchase analysis and recommendations using MinHash, LSH, frequent itemsets,
association rules and customer clustering.

## Setup

Install Python and Git LFS. From the project folder, run:

```bash
git lfs install
git lfs pull
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-recommendations.txt scipy mlxtend
```

Git LFS stores the CSV and Parquet files. The `mlxtend` package is used to check
frequent itemset results against FP-Growth.

## Running the notebooks

Open the project folder in VS Code or Jupyter and select the `.venv` Python kernel.
Run cells from top to bottom.

1. `Database_Loading.ipynb` prepares the data.
2. `Similar_Users.ipynb` finds similar users with MinHash and LSH.
3. `Frequent_Itemsets.ipynb` mines itemsets and association rules.
4. `Recommendations.ipynb` generates related item and personalized recommendations.
5. `Recommendation_Evaluation.ipynb` compares recommendations with popularity and
   personal frequency baselines on 5,000 held out users.

If the processed files have already been downloaded, the recommendation notebooks
can run without repeating the earlier steps.

For clustering, run `KMeansClustering.ipynb` first to create the user features, then
`BFRClustering.ipynb`. `MapReduce.ipynb` contains the MapReduce clustering work.

## Folders

- `data/`: original dataset files.
- `processed/`: prepared data and algorithm outputs.
- `results/`: experiment results.
