# AI/ML Colab Notebooks

This repository contains a collection of Google Colab and Jupyter notebooks for practicing core artificial intelligence, machine learning, deep learning, computer vision, natural language processing, and transformer-based generative AI workflows.

The notebooks are organized as hands-on examples. Most of them use common Python ML libraries such as `scikit-learn`, `pandas`, `matplotlib`, `keras`, `tensorflow`, `nltk`, `datasets`, and `transformers`.

## Repository Contents

| Notebook | Topic |
| --- | --- |
| `Ai ML(K-Neighbour Regressor).ipynb` | K-nearest neighbors regression using a Swiss roll dataset |
| `Ai_Lab_prep.ipynb` | Mixed AI/ML lab preparation covering regression, classification, NLP, SVM, KNN, and neural network examples |
| `CNN.ipynb` | Convolutional neural network model for image classification with MNIST |
| `Deep Learning Images.ipynb` | Basic deep learning image classification workflow |
| `Deep Learning.ipynb` | Neural network training with preprocessing and model evaluation |
| `Generative AI and Transformers.ipynb` | Transformer and language-model workflow using Hugging Face libraries |
| `ML2_Linear_Regressor.ipynb` | Linear regression model training and evaluation |
| `ML3.ipynb` | California housing regression with train/test split and metrics |
| `Naives_Bayes.ipynb` | Simple text classification using Naive Bayes |
| `Natural Language.ipynb` | NLP preprocessing with tokenization, stemming, lemmatization, stopwords, and sentiment analysis |
| `Normalizing_Data.ipynb` | Data normalization, label encoding, logistic regression, and validation evaluation |

## How to Use

### Run in Google Colab

1. Open any `.ipynb` notebook from this repository.
2. Click **Open in Colab** if viewing through GitHub, or upload the notebook directly to Google Colab.
3. Run the cells from top to bottom.
4. Install any missing package inside Colab when required, for example:

```python
!pip install transformers datasets nltk kagglehub
```

### Run Locally

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install common dependencies:

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn tensorflow keras nltk transformers datasets torch kagglehub
```

Start Jupyter:

```bash
jupyter notebook
```

Then open the notebook you want to run.

## Notes

- Some notebooks use datasets downloaded from libraries such as `sklearn`, `keras`, Hugging Face `datasets`, or `kagglehub`.
- Some transformer or generative AI examples may run better in Google Colab with GPU enabled.
- If an NLP notebook uses NLTK resources, you may need to download them inside the notebook:

```python
import nltk
nltk.download("punkt")
nltk.download("stopwords")
nltk.download("wordnet")
nltk.download("vader_lexicon")
```

## Suggested Repository Structure

This repository is currently notebook-focused. If the project grows, consider adding:

- `requirements.txt` for reproducible dependency installation
- `data/` for small sample datasets or download instructions
- `models/` for saved model artifacts, if they are small enough for GitHub
- `src/` for reusable Python scripts and helper functions

## Author

Created by Muhammad as a collection of AI and machine learning practice notebooks.
