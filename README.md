# WHITE-WINE-QUALITY-ANALYSIS

A Python exploration of chemical measurements and sensory ratings for 4,898 white wines from northern Portugal.

🎓 **Context**

Thiago Pena Silverio completed this project for the Data Mining module at City College Dublin. The analysis examines how ratings are distributed and which chemical measurements stand out under the interquartile range (IQR) rule.

📁 **Folders**

- [Notebooks](Notebooks/White_Wine_Quality.ipynb) contains the executed analysis, descriptive statistics and boxplots.
- [Data](Data/winequality-white.csv) contains the original white wine CSV used in the notebook.

🛠️ **Tech Stack**

Python, pandas, Matplotlib and Jupyter.

🎖️ **Findings**

- All 4,898 records have complete measurements. The most frequent quality score was 6, recorded for 2,198 wines.
- A chloride concentration above 0.071 flagged 201 wines. The notebook keeps a separate subset of 4,697 records for comparison.
- The boxplots use the full dataset. Seven wines exceeded the upper IQR fence for residual sugar and 124 exceeded it for sulphates.

🖥️ **How to Run**

From the repository root, run:

```sh
python -m pip install jupyterlab pandas matplotlib
python -m jupyterlab Notebooks/White_Wine_Quality.ipynb
```

Choose **Run All Cells**. The notebook reads the bundled dataset from the Data folder.

**Data credit**

P. Cortez, A. Cerdeira, F. Almeida, T. Matos and J. Reis (2009). The white wine CSV is distributed unchanged. [UCI Wine Quality dataset](https://doi.org/10.24432/C56S3T) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
