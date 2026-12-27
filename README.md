# mRNA-UTR-ThermoCNN
Structure-aware 5'-UTR translation efficiency prediction (`GEO: GSE114002`, N = 20,000).
- **Biophysical Baseline**: 5 sequence and structural features (`mfe_full`, `mfe_cap15`, `gc`, `uaug`, `open10`) with 5-fold `XGBRegressor(max_depth=3)` (`r = 0.614 ± 0.011`).
- **Deep Learning Engine**: `(N, 5, 50)` One-Hot + pairing-channel 3-layer `PyTorch Conv1d` (`[64, 128, 256]`, `patience=5` Early Stopping, `r = 0.599 ± 0.014`).
- **Key Finding**: Upstream `AUG` codons and stronger predicted 5'-end secondary structures (`MFE < -5.0 kcal/mol`) were associated with lower Mean Ribosome Load (`MRL`).
![5'-UTR Translation Efficiency & Repression](fig_m1_utr_cnn.png)
