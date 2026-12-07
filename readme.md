# ENSF612 Final Project - Instacart Kaggle Dataset

## Created by Group 3

Grocery purchase analysis and recommendations using MinHash, LSH, frequent itemsets,
association rules and customer clustering.

| Members |
| -------- |
| Dylan Bowersock | 
| Zainulabdeen Jelani | 
| Varsy Gevorkyan |
| Eric Godin |

## Setup

Install Python and Git LFS. 

#### Git LFS Installation instructions (how to download and upload the large files from this repository):

| Windows | Mac | Ubuntu/Debian | Fedora/RHEL/CentOS | Arch/Manjaro |
| -------- | ------ | ---- | --- | -- |
| [Git Large File System Installer page](https://git-lfs.com/) | `brew install git-lfs` | `sudo apt update && sudo apt install git-lfs` | `sudo dnf install git-lfs` | `sudo pacman -S git-lfs` |

Then run `git lfs install` once per account to set up global git hooks.

Without Git LFS, the .csv and .parquet files will not be downloaded. Only small files will be downloaded containing pointers for Git LFS to retrieve the full files.

If this code is distributed to you via a .zip that contains the .csv and .parquet files then Git LFS is unncessary as you already have the large files.

#### Setting up Python:
From the project folder, run:

```bash
git lfs install
git lfs pull
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-recommendations.txt scipy mlxtend
```

Git LFS stores the CSV and Parquet files. The `mlxtend` package is used to check frequent itemset results against FP-Growth.

## Running the notebooks

Open the project folder in VS Code or Jupyter and select the `.venv` Python kernel.
Run cells from top to bottom.

1. `Database_Loading.ipynb` prepares the data and creates baskets & transaction histories. If the data files are already downloaded with Git LFS then this file does not need to be run.

For clustering, run these files in order:

1. `KMeansClustering.ipynb` prepares user features matrix. Runs then prints information on K Means Clustering

2. `BFRClustering.ipynb` runs then prints information on BFR Clustering

3. `MapReduce.ipynb` runs then prints information on MapReduce

For the recommendation engine, run these files in order:

1. `Similar_Users.ipynb` finds similar users with MinHash and LSH.
2. `Frequent_Itemsets.ipynb` mines itemsets and association rules.
3. `Recommendations.ipynb` generates related item and personalized recommendations.
4. `Recommendation_Evaluation.ipynb` compares recommendations with popularity and personal frequency baselines on 5,000 held out users.


If the processed files have already been downloaded, the recommendation notebooks
can run without repeating the earlier steps.

## Folders

- `data/`: original dataset files.
- `processed/`: prepared data and algorithm outputs.
- `results/`: experiment results.
