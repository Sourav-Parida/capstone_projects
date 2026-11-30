# Learnlytica Capstone Projects

A collection of Jupyter notebooks covering machine learning, deep learning, generative AI and retrieval-augmented generation. Each notebook contains a self-contained project workflow, from data preparation through evaluation and reflection.

## Projects

| Notebook | Project | What it covers |
| --- | --- | --- |
| [Day 16](day16_capstone.ipynb) | Customer churn prediction | Generates synthetic telecom data, checks for leakage, compares classifiers, tunes Gradient Boosting, selects a decision threshold and interprets the model. |
| [Day 20](day20_capstone.ipynb) | Image classification | Compares a CNN trained from scratch with MobileNetV2 feature extraction and fine-tuning on CIFAR-10, with per-class evaluation and Grad-CAM. |
| [Day 22](day22_capstone.ipynb) | Energy-demand forecasting | Generates hourly demand data and compares a seasonal-naive baseline, an LSTM and an LSTM with self-attention for 24-hour forecasts. |
| [Day 26](day26_capstone.ipynb) | Customer-feedback intelligence | Uses an embedded feedback dataset for a TF-IDF sentiment baseline, semantic search, summarization, topic labeling and a text dashboard. |
| [Day 31](day31_capstone.ipynb) | Creative studio | Explores image generation and editing, captioning, CLIP-based image search, provenance and a bias probe. |
| [Day 34](day34_capstone.ipynb) | Document Q&A assistant | Builds a RAG pipeline over an embedded fictional handbook and compares dense retrieval with metadata filtering, query expansion and reranking. | 

## Getting started

Open a notebook in Jupyter Notebook or JupyterLab and run its cells in order. Install the libraries required by the project:

- **Day 16:** NumPy, pandas, Matplotlib and scikit-learn.
- **Day 20:** NumPy, Matplotlib, scikit-learn and TensorFlow. The offline setup expects CIFAR-10 and ImageNet MobileNetV2 weights in the Keras cache. The notebook saves `day20_best.keras`.
- **Day 22:** NumPy, Matplotlib and TensorFlow. The notebook generates its own data and saves trained models.
- **Day 26:** NumPy, pandas, scikit-learn, sentence-transformers and transformers, along with the specified model weights.
- **Day 31:** PyTorch, NumPy, Pillow, diffusers and transformers, along with the specified model weights. A GPU is recommended for image generation.
- **Day 34:** NumPy, PyTorch, transformers, sentence-transformers and sentencepiece. Running the reflection cell can create `day34_capstone_measured.ipynb` with the measured comparison.

Model weights and datasets may require internet access if they are not already cached. Check model availability and licenses before use. The notebooks currently have no saved execution counts; run them in a suitable environment to produce and review outputs.

The datasets and evaluations in several projects are small or synthetic. In particular, Day 26's locally executed sentiment baseline scored 5 out of 12 on its held-out split, and Day 34 evaluates six questions. These examples are educational and do not establish production performance.
