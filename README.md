<div align="center">

# UtilMem

### Benchmarking Evidence Utilization in Long-Term Conversational Memory


[![EMNLP 2026](https://img.shields.io/badge/EMNLP%202026-Main%20Conference-4C6EF5)](https://2026.emnlp.org/)
[![Dataset](https://img.shields.io/badge/🤗%20Dataset-Hugging%20Face-FFD21E)](https://huggingface.co/datasets/KrisQ/utilmem)

</div>

UtilMem is a diagnostic benchmark for evaluating whether long-term conversational memory systems can retrieve and integrate distributed evidence into grounded, task-oriented responses under retrieval interference.

The benchmark contains **1,717 evaluation instances** across five domains: learning support, finance guidance, mental wellness, fitness coaching, and document analysis. It tests dense multi-session reasoning, implicit retrieval, long-form evidence composition, and robustness to semantically similar distractors.

## Dataset

The benchmark data are available on Hugging Face:

**[KrisQ/utilmem](https://huggingface.co/datasets/KrisQ/utilmem)**

## Release Status

- ✅ Benchmark dataset
- 🚧 Evaluation and benchmark-construction code — coming soon

More code and documentation will be released soon.

## License

This dataset is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0) license](https://creativecommons.org/licenses/by-nc/4.0/).

## Citation

If you use this dataset, please cite:

```bibtex
@inproceedings{qing-etal-2026-utilmem,
  title = "{UTILMEM}: Benchmarking Evidence Utilization in Long-Term Conversational Memory",
  author = "Qing, Peijun and Shi, Fobo and Vosoughi, Soroush",
  booktitle = "Proceedings of the 2026 Conference on Empirical Methods in Natural Language Processing",
  year = "2026",
  pages = "37249--37272",
  doi = "10.18653/2026.emnlp-main.1639",
  url = "https://aclanthology.org/2026.emnlp-main.1639/"
}
```
