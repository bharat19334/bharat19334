<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:f12711,100:f5af19&height=190&section=header&text=Machine%20Learning&fontSize=46&fontColor=ffffff&fontAlignY=42&desc=Notebooks%20%C2%B7%20Notes%20%C2%B7%20Experiments%20%E2%80%94%20one%20concept%20at%20a%20time&descAlignY=64&descSize=16" width="100%" alt="banner"/>

<h3>📓 A hands-on ML notebook: concepts, code and experiments, documented in public</h3>

<p>
  <img src="https://img.shields.io/badge/language-Python-f5af19?style=flat-square&logo=python&logoColor=white" alt="python"/>
  <img src="https://img.shields.io/badge/library-scikit--learn-f12711?style=flat-square&logo=scikitlearn&logoColor=white" alt="sklearn"/>
  <img src="https://img.shields.io/badge/env-Jupyter-orange?style=flat-square&logo=jupyter&logoColor=white" alt="jupyter"/>
  <img src="https://img.shields.io/badge/mode-learning%20in%20public-2ea44f?style=flat-square" alt="mode"/>
  <img src="https://img.shields.io/github/last-commit/bharat19334/machine-learning?style=flat-square&color=blueviolet" alt="last commit"/>
</p>

<p>
  <a href="#-how-this-repo-works">How it works</a> ·
  <a href="#-learning-map--progress">Learning map</a> ·
  <a href="#-learning-log">Log</a> ·
  <a href="#-mini-projects">Projects</a> ·
  <a href="#-run-it-locally">Run locally</a>
</p>

</div>

<br/>

> **Why this repo exists:** reading and watching feels like progress, but typing the code, breaking it and fixing it is where learning actually happens. So every concept I finish becomes a notebook here.

<br/>

## 🧭 How this repo works

<table>
  <tr>
    <td align="center" width="25%"><h3>1️⃣ Learn</h3><sub>Study one concept with pause-and-think breaks</sub></td>
    <td align="center" width="25%"><h3>2️⃣ Code</h3><sub>Re-implement the idea without peeking</sub></td>
    <td align="center" width="25%"><h3>3️⃣ Break</h3><sub>Change data, params, assumptions — see what fails</sub></td>
    <td align="center" width="25%"><h3>4️⃣ Write</h3><sub>Add 3–5 lines of notes in my own words</sub></td>
  </tr>
</table>

Every notebook follows the same skeleton so the repo stays easy to revisit:

```text
📄 NN_Topic.ipynb
 ├── What problem does this solve?
 ├── Intuition (no formulas first)
 ├── Implementation (scratch → sklearn)
 ├── Where it fails / gotchas
 └── Key takeaways
```

<br/>

## 🗺️ Learning map & progress

Tick boxes are updated as I complete each topic.

<details open>
<summary><b>📦 Module 1 — Foundations</b></summary>

- [ ] What is ML? AI vs ML vs DL
- [ ] Types of ML: supervised, unsupervised, semi-supervised, reinforcement
- [ ] Batch vs online learning, instance vs model based learning
- [ ] Challenges in ML & ML development life cycle
- [ ] Data gathering & working with CSV / JSON / SQL / APIs
- [ ] Pandas deep dive & Exploratory Data Analysis (EDA)
</details>

<details>
<summary><b>🧹 Module 2 — Feature Engineering</b></summary>

- [ ] Standardization & Normalization
- [ ] Encoding categorical data (Ordinal, One-Hot)
- [ ] ColumnTransformer & sklearn Pipelines
- [ ] Function, Power & Quantile transformers
- [ ] Binning & Binarization
- [ ] Missing values: CCA, mean/median, mode, KNN & Iterative imputer, missing indicator
- [ ] Outliers: Z-score, IQR, percentile, winsorization
- [ ] Feature construction & feature splitting
- [ ] PCA (intuition → implementation)
</details>

<details>
<summary><b>📈 Module 3 — Regression</b></summary>

- [ ] Simple & Multiple Linear Regression
- [ ] Gradient Descent: batch, stochastic, mini-batch
- [ ] Polynomial Regression
- [ ] Bias–variance trade-off
- [ ] Regularization: Ridge, Lasso, ElasticNet
</details>

<details>
<summary><b>🎯 Module 4 — Classification</b></summary>

- [ ] Logistic Regression (and the maths behind it)
- [ ] Perceptron, Softmax regression
- [ ] Confusion matrix, precision, recall, F1
- [ ] Naive Bayes
- [ ] K-Nearest Neighbors
- [ ] Support Vector Machines
</details>

<details>
<summary><b>🌳 Module 5 — Trees & Ensembles</b></summary>

- [ ] Decision Trees (entropy, Gini, information gain)
- [ ] Bagging & Random Forest
- [ ] Boosting: AdaBoost, Gradient Boosting, XGBoost
- [ ] Voting & Stacking
</details>

<details>
<summary><b>🔍 Module 6 — Unsupervised Learning</b></summary>

- [ ] K-Means clustering & elbow method
- [ ] Hierarchical clustering
- [ ] DBSCAN
</details>

<details>
<summary><b>🚢 Module 7 — Evaluation, Tuning & Deployment</b></summary>

- [ ] Cross-validation
- [ ] GridSearchCV & RandomizedSearchCV
- [ ] Saving models (pickle / joblib)
- [ ] Wrapping a model in a small web app / API
</details>

<br/>

## 📅 Learning log

| # | Date | Topic | Notebook | Status |
|:-:|:----:|-------|:--------:|:------:|
| 01 | — | *Introduction to ML* | [Open](#) | ⬜ |
| 02 | — | *Types of ML* | [Open](#) | ⬜ |
| 03 | — | *Your next topic* | [Open](#) | ⬜ |

<sub>Add one row per session. Even a 20-minute session counts — consistency beats intensity.</sub>

<br/>

## 🧪 Mini projects

| Project | What it does | Stack | Link |
|---------|--------------|-------|:----:|
| *House price predictor* | Regression pipeline with feature engineering | pandas, sklearn | 🔜 |
| *Spam / sentiment classifier* | Text classification baseline | sklearn | 🔜 |
| *Customer segmentation* | Clustering on real-world style data | K-Means, PCA | 🔜 |

<br/>

## 🗂️ Repo layout

```text
.
├── 01-foundations/
├── 02-feature-engineering/
├── 03-regression/
├── 04-classification/
├── 05-trees-and-ensembles/
├── 06-unsupervised/
├── 07-evaluation-and-deployment/
├── projects/
├── datasets/              # small CSVs or download links
├── cheatsheets/           # one-page summaries
└── requirements.txt
```

<br/>

## ⚡ Run it locally

```bash
git clone https://github.com/bharat19334/machine-learning.git
cd machine-learning

python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux

pip install -r requirements.txt
jupyter notebook
```

<details>
<summary>📦 <code>requirements.txt</code> starter</summary>

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
jupyter
```
</details>

<br/>

## 📚 References

- *Hands-On Machine Learning* by Aurélien Géron, for deeper reading
- [scikit-learn docs](https://scikit-learn.org) and [Kaggle](https://www.kaggle.com), for reference and datasets

<br/>

<div align="center">

### 📫 Let's connect

<a href="https://github.com/bharat19334"><img src="https://img.shields.io/badge/GitHub-bharat19334-24292e?style=flat-square&logo=github" alt="github"/></a>
<a href="https://www.linkedin.com/in/bharatgoswami19"><img src="https://img.shields.io/badge/LinkedIn-bharatgoswami19-0a66c2?style=flat-square&logo=linkedin" alt="linkedin"/></a>

<br/><br/>

<sub>If something here helped you, a ⭐ keeps me motivated to keep shipping notebooks.</sub>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:f5af19,100:f12711&height=60&section=footer" width="100%" alt="footer"/>

</div>
