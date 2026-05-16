**Installation**

Run this in Anaconda prompt in this sequence



*conda create -n myenv python=3.13*

*conda activate myenv*

*pip install -r requirements.txt*

*pip install notebook*







**setup**

Ensure that the CVD dataset is placed in the same folder as the analysis.ipynb in jupyter notebook









**Description**

This project analyzes a cardiovascular disease (CVD) dataset using both linear and tree-based machine learning models to compare predictive performance. Special attention is given to healthcare constraints such as interpretability and model reliability. Model explanations are provided using SHAP (SHapley Additive exPlanations), enabling feature importance analysis and identification of key risk factors associated with CVD outcomes.





**Files**

CVD\_analysis.ipynb\_nptebook - main script

requirements.txt - prerequisite libraries

cardio\_train.csv - dataset used







**Notes**



1. The requirements.txt file may include additional dependencies beyond those strictly required. All listed packages can be installed safely to ensure compatibility.
2. When running the SHAP computation block in jupyter notebook, a FutureWarning warning message may appear. This is due to the depreciation of one of the arguments passed when creating the SHAP explainer object. This warning can be safely ignored.

