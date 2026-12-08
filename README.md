# Aircraft Engine RUL Prediction: Assignment 1

**Student:** Rana Kabeer Ali  
**ID:** F2024376363  
**Course:** Machine Learning A9  
**Dataset:** NASA C-MAPSS, FD004  

## Project contents
- `Research_Paper.pdf` — Assignment 01 Report as IEEE format.
- `Preprocessing.ipynb` — executed preprocessing and EDA notebook.
- `processed_data/` — six CSV files exported by the notebook (see below).
- `CMAPSSData/` — original NASA data files; do not upload the large raw archive to GitHub. Link to the NASA source instead.

## Dataset
NASA C-MAPSS Turbofan Engine Degradation Simulation Data Set, subset FD004:
https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/

The dataset is simulator-generated. Check the terms included with the downloaded archive before redistributing raw data; the NASA metadata consulted for this report did not specify a separate licence.

## Processed CSV files
The notebook exports:
1. `train_processed.csv`
2. `test_processed.csv`
3. `train_selected.csv`
4. `test_selected.csv`
5. `train_global_processed.csv`
6. `test_global_processed.csv`

Training CSVs retain full engine trajectories. Test CSVs contain one final observation per test engine and the official test RUL target for evaluation.

## How to run
1. Check the Python runtime with `python --version`. The executed notebook did not record the exact Python version, so enter the version used on your machine here before submission.
2. Install the libraries used by the notebook:
   `pip install numpy pandas matplotlib seaborn scikit-learn jupyter`
3. Place the original `CMAPSSData` folder beside the notebook. It should contain `train_FD004.txt`, `test_FD004.txt`, and `RUL_FD004.txt`.
4. Open the notebook and run all cells from top to bottom. The notebook file included in this project is `Preprocessing.ipynb`.
5. The notebook creates `processed_data/` and exports the six CSV files.

## Reproducibility notes
- The notebook uses `random_state = 42` and six K-Means clusters.
- Scaling, clustering, normalization statistics, and sensor selection are fitted on training data only.
- The official test RUL labels are used only for baseline evaluation.
- The baseline predicts the training mean RUL (133.3114 cycles); test MAE = 60.0352 and RMSE = 71.8279 cycles.

## Contribution
Rana Kabeer Ali: problem framing, dataset exploration, preprocessing implementation, analysis, and report preparation.

## AI assistance
Generative AI assistance was used to help reorganize and revise manuscript wording. The author is responsible for verifying the notebook outputs, references, and final claims.