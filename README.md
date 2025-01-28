# Medical insurance charge prediction

This Numerical Analysis Methods project fits multiple linear regression to medical insurance charges and compares gradient descent with two Newton updates. The [notebook](insurance-regression.ipynb) contains the implementation, exploratory analysis, convergence plots, and test results.

The [project brief (PDF)](numerical-analysis-project-brief.pdf) covers the assignment requirements in English.

**Numerical Analysis Methods · 1st Semester 2024–25 · Dr. Somayeh Sohrabi**

This is a reconstructed and completed archive of the coursework. The Git snapshot uses the timestamp of the last surviving coursework notebook as its archival date.

## Results

The experiment uses an 80/20 split with seed 42. The notebook removes one exact duplicate and retains the high-cost observations. The three optimizers start from zero and share the same features and stopping threshold. The gradient and Hessian come from the squared-error objective, and the notebook uses scikit-learn solely for splitting the data.

On the 268 held-out records, all three methods reach a test R² of 0.8853 and an MSE of approximately 21.08 million USD². The training-mean baseline has a test MSE of 185.30 million USD².

### Training loss

![Training loss versus parameter updates for the three optimization methods](figures/training-loss.png)

Fixed-step gradient descent takes 164 coefficient updates, the first-order Newton line search takes 88, and the full Newton step takes one. Update counts measure convergence steps. The methods do different amounts of work per update.

### Coefficient paths

![Projected optimizer paths from zero to the optimum on training loss contours](figures/coefficient-paths.png)

The plot projects each method's iterates onto the intercept and the standardized smoking coefficient. The open circle marks the shared starting point, and the cross marks the optimum.

### Held-out predictions

![Scatter plot of predicted versus observed charges with an exact-agreement diagonal](figures/predicted-vs-observed.png)

Points on the diagonal indicate exact agreement. The largest underpredictions occur among records with high observed charges.

## Run the notebook

From the repository root, use Python 3.11 or newer in a virtual environment.

```sh
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab insurance-regression.ipynb
```

In JupyterLab, choose **Kernel → Restart Kernel and Run All Cells**. The notebook reads the included CSV directly.

## Dataset

[`DataSet.csv`](DataSet.csv) is the original course copy of the Medical Cost Personal dataset. Its 1,338 rows match the `insurance.csv` records distributed with Brett Lantz’s *Machine Learning with R*. Kaggle lists the dataset under the Open Database License (ODbL) for the database and the Database Contents License (DbCL) for its contents. [Matching CSV](https://github.com/stedy/Machine-Learning-with-R-datasets/blob/d20658ec6d336af2d4ddb5fd72b6f677dd46136e/insurance.csv) · [Kaggle dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance) · [ODbL](https://opendatacommons.org/licenses/odbl/1-0/) · [DbCL](https://opendatacommons.org/licenses/dbcl/1-0/)

| Field | Meaning |
| --- | --- |
| `age` | Age in years |
| `sex` | Recorded sex category |
| `bmi` | Body mass index in kg/m² |
| `children` | Number of children covered by insurance |
| `smoker` | Recorded smoking status |
| `region` | US residential region |
| `charges` | Medical insurance charge in USD, used as the prediction target |
