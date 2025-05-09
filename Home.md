# ASAP: Allele-Specific ATAC-seq Prediction
## Early feature extraction determines performance: systematic evaluation of deep learning models for high-resolution chromatin accessibility prediction

![Screenshot 2025-05-10 at 00 11 12](https://github.com/user-attachments/assets/01bfcd97-6fc8-4150-9013-9217b0866047)

This repository provides a framework for fine-grained prediction of chromatin accessibility from DNA sequence, using ConvNeXt V2 blocks as powerful feature extractors. By integrating these blocks into diverse model architectures—including CNNs, LSTMs, dilated CNNs, and transformers—we demonstrate consistent performance gains, with the ConvNeXt-based dilated CNN achieving the most robust and shape-preserving predictions of ATAC-seq signal at 4 bp resolution. Our codebase includes benchmarks and tools for cell-type-specific chromatin modeling at high resolution.

**Input to the model:** DNA sequence (`.fa`)

**Output of the model:** ATAC-seq signal (`.npz` or `.bigwig`)

Use the links below to get started:

* [Installation](https://github.com/BoevaLab/ASAP/wiki/Installation)
* [Model Training](https://github.com/BoevaLab/ASAP/wiki/Model-Training)
* [Model Evaluation](https://github.com/BoevaLab/ASAP/wiki/Model-Evaluation)
* [Predicting SNV Effects on ATAC-seq](https://github.com/BoevaLab/ASAP/wiki/Predict-SNV-Effects-on-ATAC%E2%80%90seq)
* [Exporting Predictions](https://github.com/BoevaLab/ASAP/wiki/Export-Predictions)
