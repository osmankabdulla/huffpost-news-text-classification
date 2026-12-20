# HuffPost News Classification: CNNs vs. BERT-Tiny

40,000 sampled news articles, 41 labels and macro-F1 model selection; selected CNN achieved 0.3636 test macro-F1.

## Approach
- Cleaned, deduplicated and sampled the dataset; maintained stratified 32,000/4,000/4,000 splits.
- Established a mean-pooled embedding baseline, then trained convolutional architectures with a targeted dropout ablation.
- Compared frozen versus partially fine-tuned BERT-Tiny, selected by validation macro-F1, restored the validation-selected CNN checkpoint and evaluated the held-out test set.

## Recorded results
- Recorded validation macro-F1: baseline 0.3457, initial CNN 0.3767, dropout CNN 0.3807, frozen BERT-Tiny 0.2340, partially fine-tuned BERT-Tiny 0.3076.
- Held-out 4,000-article test: CNN macro-F1 0.3636, weighted F1 0.5069, accuracy 50.35%.

## Limitations
BERT-Tiny trained on a 12,000-example subset versus 32,000 examples for custom models, with fewer epochs. This is not a compute-controlled conclusion about all transformers; class overlap and minority-category recall remained challenges.

## Project files

- [01_data_and_baseline.ipynb](01_data_and_baseline.ipynb)
- [02_cnn_bert_comparison.ipynb](02_cnn_bert_comparison.ipynb)
- [technical_report.pdf](technical_report.pdf)

The portfolio notebooks preserve selected original implementation and aggregate outputs. Course prompts, assessment responses, grading code, raw article previews and submission checklists were removed. Notebooks have been syntax-checked, not retrained after editing.

The technical report retains the original experiment, recorded metrics, limitations, references and AI-use disclosure.

Use the HuffPost News Category dataset referenced by the notebooks and follow the original split/seed logic. Model weights and raw article data are not included; rerun training to reproduce checkpoints.

## Provenance and disclosure
Boston University M.S. Data Science coursework. Portfolio presentation reorganized with AI assistance; original implementation and recorded analysis retained where available. Notebook-specific AI-use acknowledgments are preserved where present. Results checked against saved artifacts; notebooks not rerun end-to-end.
