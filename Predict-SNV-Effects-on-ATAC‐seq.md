An example script to predict SNV effects using asap has been defined in `tutorials/predict_snv_atac.py`.

```python
asap.predict_snv_atac(experiment_name, model, snv_file, signal_file, logs_dir, out_dir, genome, chroms=[*range(1,23)], use_map=False, export_bigwig=None)
```
Predict ATAC-seq for SNVs using a pre-trained model. The results are stored in a csv with allele-specific predictions for each SNV. For each SNV, the predictions are made using a 2048bp DNA sequence centered at the SNV. The csv contains the predicted log-transformed ATAC-seq signal for reference and alternate allele. An example of an input snv file and generated output can be found [here](https://github.com/BoevaLab/ASAP/tree/main/data). 

Args:
   * `experiment_name` (str): The name of the experiment. This will be used to load model checkpoints.
   * `model` (str): The model name to evaluate. Choose from [cnn, lstm, dcnn, convnext_cnn, convnext_lstm, convnext_dcnn, convnext_transformer].
   * `snv_file` (str): The path to the SNV VCF file.
   * `signal_file` (str): The path to the signal file.
   * `logs_dir` (str): The directory to save logs.
   * `out_path` (str): The output path for results.
   * `genome` (str): The reference genome.
   * `chroms` (List[int]): List of chromosomes to consider for prediction.
   * `use_map` (bool): Whether to use mappability for the model.
   * `export_bigwig` (str): Export predictions as bigwig. Choose from [ref, alt, both].

Returns:
   * None

### Optional
[tutorials/plot_snv_atac.ipynb](https://github.com/BoevaLab/ASAP/blob/main/tutorials/plot_snv_atac.ipynb) illustrates how to visualize the predicted ATAC-seq signal and to calculate the fold change between predicted ATAC-seq for the reference and the alternate alleles. An example of such a visualization can be seen below:
<img width="855" height="408" alt="image" src="https://github.com/user-attachments/assets/66a3fa3a-ba57-4356-85a3-54918216edac" />
