# ☕ Starbucks Data Analysis & Customer Segmentation

A clean, end‑to‑end analysis of Starbucks Rewards data focusing on customer behavior, offer performance, and simple segmentation. The project is centered around the notebook:

**`starbucks-data-analysis-customer-segmentation.ipynb`**

---

## 🔍 TL;DR

* Load customer, offer, and event data
* Clean/transform key fields (dates, event labels, channels, etc.)
* Build derived tables (e.g., `event_offer`), compute KPIs like **offer completion rate**
* Visualize trends (member growth over time, completion % by offer)
* (Optionally) run a lightweight customer segmentation

---

## 🎯 Goals

* Understand which offers perform best and why
* Track **member signup trends** and engagement over time
* Compute **completion rates** (completed / received)
* Provide reusable code snippets and visualizations
* Lay groundwork for simple clustering/segmentation

---

## 🗂️ Project Structure

```
.
├── starbucks-data-analysis-customer-segmentation.ipynb  # Main analysis notebook
├── data/                                                # Put your raw data here (see below)
├── output/                                              # Figures/tables saved from the notebook (optional)
└── README.md                                            # This file
```

> Tip: If your dataset uses different filenames/paths, adjust the notebook’s data-loading cell accordingly.

---

## 📦 Data

The canonical Starbucks rewards dataset typically includes three files:

* **Portfolio**: Offer metadata (id, channels, difficulty, duration, reward, type)
* **Profile**: Customer attributes (id, became\_member\_on, age, income, gender)
* **Transcript**: Event logs (person, event, value/offer\_id, time)

Place them in `./data/`. Example (names may differ):

```
./data/portfolio.json
./data/profile.json
./data/transcript.json
```

> If your files are CSVs or have different names, update the notebook’s read step.

---

## ⚙️ Environment & Setup

### Option A: Conda (recommended)

```bash
conda create -n starbucks python=3.10 -y
conda activate starbucks
pip install -U pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Option B: `requirements.txt`

Create and install:

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
```

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

1. **Clone** this repo and **cd** into it
2. Ensure data files are in `./data/`
3. Start Jupyter:

   ```bash
   jupyter notebook
   ```
4. Open **`starbucks-data-analysis-customer-segmentation.ipynb`** and run cells top‑to‑bottom

---

## 🧹 Data Cleaning Highlights

* Strip accidental whitespace from column names:

  ```python
  df.columns = df.columns.str.strip()
  ```
* Convert membership date to datetime (often encoded as `YYYYMMDD`):

  ```python
  profile['became_member_on'] = pd.to_datetime(profile['became_member_on'], format='%Y%m%d')
  ```
* Standardize event labels (watch for underscores vs spaces):

  ```python
  transcript['event'] = transcript['event'].str.strip().str.lower()
  # e.g., 'offer received', 'offer viewed', 'offer completed'
  ```
* Expand nested value dicts (offer id/amounts) into tidy columns where needed.

---

## 📈 Key Analyses

### 1) Member Growth Features

Create year/month/day features from `became_member_on` and visualize trends.

### 2) Offer Event Join (`event_offer`)

Build a tidy table with columns like: `person`, `event`, `offer_alias`, `reward`, `channels`, `difficulty`, `duration`, `offer_type`, `hours_since_start`, `days_since_start`, etc.

### 3) Completion Rate by Offer

Compute:

```python
received = event_offer[event_offer['event'] == 'offer received']
completed = event_offer[event_offer['event'] == 'offer completed']

p0 = received['offer_alias'].value_counts()
p2 = completed['offer_alias'].value_counts()

overall_complete_rate = (p2 / p0 * 100).fillna(0).sort_values(ascending=False)
```

Plot with labels:

```python
import matplotlib.pyplot as plt
import numpy as np

plt.figure(figsize=(10,6))
bars = plt.bar(overall_complete_rate.index, overall_complete_rate.values)
plt.title('Overall Offer Completion Rate (%)')
plt.ylabel('Completion %')
plt.ylim(0, overall_complete_rate.max() + 20)
for i, v in enumerate(overall_complete_rate.values):
    plt.text(i, v + 2, f"{v:.1f}%", ha='center')
plt.show()
```

### 4) (Optional) Simple Segmentation

* Select features (e.g., spending proxies, offer interaction counts, recency, demographics)
* Scale features and run **KMeans** to create 3–5 clusters
* Profile clusters via bar/violin plots

---

## 🧪 Reproducibility

* Random seeds set where applicable for clustering
* Figures can be saved to `./output/` by enabling the corresponding cell(s)

---

## 🛠️ Troubleshooting (Common Gotchas)

* **KeyError when dropping `Unnamed: 0`**:
  Use `errors='ignore'` or set `index_col=0` when reading CSVs.
* **`.dt` accessor error**:
  Convert to datetime first: `pd.to_datetime(col, format='%Y%m%d')`.
* **Matplotlib date formatter typo**:
  Use `mdates.DateFormatter('%Y-%b')` (not `DataFormater`).
* **NaNs in completion rates**:
  Align series before division: `p2, p0 = p2.align(p0, join='inner')` and ensure consistent event labels (`'offer received'` vs `'offer_received'`).
* **DatetimeIndex `.values`**:
  Use `.values` or `.to_numpy()` (not `.value`).

---

## 📊 Example Outputs

* Member growth by month (line plot)
* Completion rate by offer (bar with % labels)
* Channel effectiveness comparisons
* Cluster profiles (if segmentation enabled)

> Screenshots/plots can be added to `README` once generated.

---

## 📜 License

MIT License (feel free to change)

---

## 🙌 Acknowledgments

* Starbucks/Udacity dataset structure conventions
* Open‑source Python stack: pandas, NumPy, Matplotlib, Seaborn, scikit‑learn

---

## ✍️ Notes for Maintainers

* Keep data paths configurable at the top of the notebook
* Pin dependency versions in `requirements.txt` for stable builds
* Add unit checks for event label consistency and missing `offer_id`
