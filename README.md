OPV PCE Prediction using Transfer Learning
This repository provides the implementation codes and processed datasets required to reproduce the machine learning results reported in our paper, 
"[Transfer Learning with Graph Neural Networks for Experimental Prediction of Organic Photovoltaic Efficiency]".

1. Repository Structure
Pretrain_GNN(2026).ipynb: GNN pretraining pipeline utilizing the Harvard Clean Energy Project (CEP) dataset (Section 3.1).

fine-tuning(2026).ipynb: Residual adapter fine-tuning pipeline for electronic representation (Section 3.2).

ML-LGBM(2026).ipynb: LightGBM-based PCE prediction pipeline (Section 3.3).

ML data(Github).csv: The final processed numerical dataset containing all 1,346 device records used for PCE prediction.

*.pt & *.save: Pretrained model weights, fine-tuned weights, and scaler parameters.

2. Data Disclosure Policy
We have adopted a tiered data disclosure strategy to ensure transparency while strictly complying with institutional data privacy policies regarding our proprietary experimental database:

Pretraining (Section 3.1): The full CEP dataset used for GNN pretraining is provided as it is based on the publicly available Harvard CEP database.

Fine-tuning (Section 3.2): As this pipeline requires raw molecular SMILES information, which is subject to confidentiality, we provide structured dummy datasets.

PCE Prediction (Section 3.3): We have disclosed the actual processed numerical dataset (ML data(Github).csv). This dataset includes all 1,346 device records, GNN-imputed electronic descriptors (D HOMO, D LUMO), and processing parameters, enabling the full reproduction of the reported prediction metrics (R², MAE, RMSE).

3. How to Reproduce
Environment Setup: Install the required dependencies listed in requirements.txt.

Execution: Follow the order of the provided Jupyter notebooks (Pretrain_GNN.ipynb → fine-tuning.ipynb → ML-LGBM.ipynb).

Verification: You can evaluate the performance of our models using the provided weight files and the processed ML data(Github).csv.


# Note on Numerical Reproducibility
Please note that the predicted PCE values may exhibit minor variations (typically within the range of ±0.01) compared to the results reported in the paper. These minor discrepancies in the second decimal place are expected due to differences in computing environments, such as:
- GPU hardware architecture and driver versions.
- Differences in floating-point operations across CPU/GPU backends.
- Variations in underlying library versions (e.g., PyTorch, LightGBM).

Despite these minor numerical fluctuations inherent in machine learning workflows, the overall model performance trends, feature importance rankings (SHAP analysis), and comparative metrics remain consistent with the findings presented in the paper.
