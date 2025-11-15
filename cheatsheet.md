# COMPLETE COMMAND REFERENCE: Load to Clustering (Sequential Order)

## PART 1: DATA LOADING & EXPLORATION

### Load Data

```python
import pandas as pd
df = pd.read_csv('file.csv')
df = pd.read_excel('file.xlsx')
df = pd.read_json('file.json')
```

### Basic Inspection

```python
df.head()           # First 5 rows
df.head(10)         # First 10 rows
df.tail()           # Last 5 rows
df.shape            # (rows, cols)
df.info()           # Column types, non-null counts
df.dtypes           # Data types per column
df.columns          # Column names
df.index            # Row indices

# Print with labels
print('Shape:', df.shape)
print('Train set:', X_train.shape)
print('Test set:', X_test.shape)
print('\nFirst 5 rows:')
print(df.head())
print('\nDataset Info:')
print(df.info())
print('\nSummary Statistics:')
print(df.describe())
print('\nUnique values per column:')
print(df.nunique())
print('\nMissing values:')
print(df.isna().sum())
```

### Summary Statistics

```python
df.describe()                                    # Numeric summary
df.describe(include='all')                       # All columns
df.select_dtypes(include='number').describe()    # Only numeric
df.select_dtypes(include='object').describe()    # Only categorical
df['col'].describe()                             # Single column
```

### Unique & Counts

```python
df.nunique()                    # Unique count per column
df['col'].nunique()             # Unique count for one column
df['col'].unique()              # Array of unique values
df['col'].value_counts()        # Frequency count
df['col'].value_counts(normalize=True)  # Proportions
df['col'].value_counts().head(10)       # Top 10
df['col'].value_counts().to_dict()      # Convert to dictionary
pd.Series(labels).value_counts()        # Value counts from array
pd.Series(labels).value_counts().to_dict()  # Array to dict counts
```

### Missing Values

```python
df.isna()                       # Boolean mask
df.isna().sum()                 # Count per column
df.isna().sum().sum()           # Total missing
df.isna().mean()                # Proportion missing
df.isnull()                     # Same as isna()
df.notna()                      # Inverse
df.dropna()                     # Drop rows with any NA
df.dropna(subset=['col'])       # Drop rows where col is NA
df.fillna(0)                    # Fill with 0
df.fillna(df.mean())            # Fill with mean
df.fillna(method='ffill')       # Forward fill
df.fillna(method='bfill')       # Backward fill
```

### Duplicates

```python
df.duplicated()                 # Boolean mask
df.duplicated().sum()           # Count duplicates
df.drop_duplicates()            # Remove duplicates
df.drop_duplicates(subset=['col'])  # Based on column
```

---

## PART 2: COLUMN SELECTION & FILTERING

### Select Columns by Type

```python
df.select_dtypes(include='number')              # Numeric only
df.select_dtypes(include=['int64','float64'])   # Specific types
df.select_dtypes(exclude='object')              # Exclude categorical
num_cols = df.select_dtypes(include='number').columns.tolist()
cat_cols = df.select_dtypes(exclude='number').columns.tolist()
```

### Access Columns

```python
df['col']                       # Single column (Series)
df[['col1','col2']]             # Multiple columns (DataFrame)
df.col                          # Dot notation (if valid name)
df.columns.tolist()             # Convert columns to list
df[num_cols].columns.tolist()   # Get column names as list

# Print with truncation
print(df.columns.tolist()[:20], '...')  # First 20 columns
print('Encoded columns:', df_encoded.columns.tolist()[:20], '...')
```

### Filter Rows

```python
df[df['col'] > 10]              # Condition filter
df[df['col'].isin(['A','B'])]   # Multiple values
df[(df['a']>5) & (df['b']<10)]  # AND condition
df[(df['a']>5) | (df['b']<10)]  # OR condition
df[~(df['col']>10)]             # NOT condition
df.query("col > 10")            # Query string
df.query("col > 10 and cat == 'X'")
```

### Filter Columns by Pattern

```python
# List comprehension to filter columns
trans_cols = [c for c in df.columns if c.startswith('Bought_')]
num_cols = [c for c in df.columns if c.startswith('num_')]
```

### Indexing

```python
df.loc[0]                       # Row by index label
df.loc[0:5]                     # Slice by label
df.loc[df['col']>10, 'col2']    # Conditional + column
df.iloc[0]                      # Row by position
df.iloc[0:5]                    # Slice by position
df.iloc[0:5, 1:3]               # Rows 0-4, cols 1-2
```

---

## PART 3: DATA TRANSFORMATION

### Column Operations

```python
df['new'] = df['a'] + df['b']   # Add column
df.drop(columns=['col'])        # Drop column
df.drop('col', axis=1)          # Same
df.rename(columns={'old':'new'})
df.assign(new=lambda d: d.a*2)  # Add computed column
df.copy()                       # Create a copy of dataframe
```

### Type Conversion

```python
df['col'].astype(int)
df['col'].astype(float)
df['col'].astype(str)
df['col'].astype('category')
df['col'].astype(bool)          # Convert to boolean
df[trans_cols].astype(bool)     # Convert multiple columns to bool
pd.to_numeric(df['col'], errors='coerce')  # Convert, set errors to NaN
pd.to_datetime(df['date_col'])

# Python type conversions
int(value)                      # Convert to integer
float(value)                    # Convert to float
int((labels_db==-1).sum())      # Convert numpy result to int
int(np.argmax(sil_scores))      # Convert to int
```

### Replace Values

```python
df.replace({'Yes':1, 'No':0})
df['col'].replace({'A':1, 'B':2})
df['col'].map({'Yes':1, 'No':0})

# Conditional operations
if 'col' in df.columns:
    # Check if column exists
    df['new'] = df['col']
if 'col' in cat_cols:
    cat_cols.remove('col')          # Remove from list if exists
```

### Apply Functions

```python
df['col'].apply(lambda x: x*2)
df.apply(lambda row: row['a']+row['b'], axis=1)  # Row-wise
df.apply(np.sqrt)               # Apply numpy function
```

### Sorting

```python
df.sort_values('col')
df.sort_values('col', ascending=False)
df.sort_values(['col1','col2'])
df.sort_values(['col1','col2'], ascending=[True, False])
df.sort_index()
```

---

## PART 4: AGGREGATION & GROUPING

### Basic Aggregation

```python
df['col'].sum()
df['col'].mean()
df['col'].median()
df['col'].min()
df['col'].max()
df['col'].std()
df['col'].var()
df['col'].count()
```

### GroupBy

```python
df.groupby('cat')['num'].mean()
df.groupby('cat').agg({'num':'mean', 'other':'sum'})
df.groupby('cat').size()
df.groupby(['cat1','cat2'])['num'].mean()
df.groupby('cat')['num'].agg(['mean','sum','count'])
```

---

## PART 5: OUTLIER DETECTION & TREATMENT

### Quantiles & IQR

```python
df['col'].quantile(0.25)        # Q1
df['col'].quantile(0.75)        # Q3
q1, q3 = df['col'].quantile([0.25, 0.75])
iqr = q3 - q1
lower = q1 - 1.5*iqr
upper = q3 + 1.5*iqr
```

### Clipping

```python
import numpy as np
df['col'] = np.clip(df['col'], lower, upper)
df['col'].clip(lower, upper)
```

### Z-Score Method

```python
from scipy import stats
z_scores = np.abs(stats.zscore(df['col']))
df[z_scores < 3]                # Keep within 3 std devs
```

---

## PART 6: ENCODING & DISCRETIZATION

### Label Encoding

```python
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
df['col_encoded'] = le.fit_transform(df['col'])
le.classes_                     # View mapping
le.inverse_transform([0,1,2])   # Decode
```

### One-Hot Encoding (pandas)

```python
pd.get_dummies(df['col'])
pd.get_dummies(df['col'], prefix='cat')
pd.get_dummies(df[['col1','col2']])
pd.get_dummies(df, columns=['col1','col2'], drop_first=True)
```

### One-Hot Encoding (sklearn)

```python
from sklearn.preprocessing import OneHotEncoder
ohe = OneHotEncoder(handle_unknown='ignore', sparse_output=False)
encoded = ohe.fit_transform(df[['col']])
ohe.get_feature_names_out(['col'])
```

### Binning / Discretization

```python
# Equal-width
pd.cut(df['col'], bins=5)
pd.cut(df['col'], bins=[0,10,20,30], labels=['low','mid','high'])
df['binned'] = pd.cut(df['col'], bins=5, duplicates='drop')

# Equal-frequency
pd.qcut(df['col'], q=5)
pd.qcut(df['col'], q=4, labels=['Q1','Q2','Q3','Q4'])
df['binned'] = pd.qcut(df['col'], q=5, duplicates='drop')
```

---

## PART 7: SCALING & NORMALIZATION

### StandardScaler (z-score)

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
df['col_scaled'] = scaler.fit_transform(df[['col']])
scaled_data = scaler.fit_transform(df[num_cols])
scaler.mean_                    # Mean used
scaler.scale_                   # Std used
```

### MinMaxScaler (0-1)

```python
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler()
df['col_norm'] = scaler.fit_transform(df[['col']])
scaled_data = scaler.fit_transform(df[num_cols])
```

### RobustScaler (outlier-resistant)

```python
from sklearn.preprocessing import RobustScaler
scaler = RobustScaler()
scaled_data = scaler.fit_transform(df[num_cols])
```

---

## PART 8: MISSING VALUE IMPUTATION

### SimpleImputer

```python
from sklearn.impute import SimpleImputer
imputer = SimpleImputer(strategy='mean')
df[num_cols] = imputer.fit_transform(df[num_cols])

imputer = SimpleImputer(strategy='median')
imputer = SimpleImputer(strategy='most_frequent')
imputer = SimpleImputer(strategy='constant', fill_value=0)
```

---

## PART 9: PIPELINE & COLUMN TRANSFORMER

### Pipeline

```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import StandardScaler

pipe = Pipeline([
    ('impute', SimpleImputer(strategy='median')),
    ('scale', StandardScaler())
])
transformed = pipe.fit_transform(df[num_cols])
```

### ColumnTransformer

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder

preprocessor = ColumnTransformer([
    ('num', StandardScaler(), num_cols),
    ('cat', OneHotEncoder(), cat_cols)
])
X_transformed = preprocessor.fit_transform(df)
```

---

## PART 10: CORRELATION & FEATURE SELECTION

### Correlation Matrix

```python
df.corr()                       # Pearson correlation
df[num_cols].corr()
df.corr(method='spearman')
df.corr(method='kendall')
```

### Correlation with Target

```python
df.corr()['target'].sort_values(ascending=False)
df[num_cols].corrwith(df['target']).abs().sort_values(ascending=False)

# Correlation with mapped target
y = df['target'].map({'Yes':1, 'No':0})
correlations = df[num_cols_for_corr].corrwith(y).abs().sort_values(ascending=False)
print(correlations.head(10))
```

### Feature Importance (Tree-Based)

```python
from sklearn.tree import DecisionTreeClassifier
clf = DecisionTreeClassifier(max_depth=5, random_state=42)
clf.fit(X, y)
clf.feature_importances_

# Create Series with feature names
pd.Series(clf.feature_importances_, index=feature_names).sort_values(ascending=False)
pd.Series(clf.feature_importances_, index=X.columns).sort_values(ascending=False)
feature_importance = pd.Series(clf.feature_importances_, index=X.columns).sort_values(ascending=False)
print(feature_importance.head(15))
```

### Variance Threshold

```python
from sklearn.feature_selection import VarianceThreshold
selector = VarianceThreshold(threshold=0.01)
X_reduced = selector.fit_transform(X)
selector.get_support()          # Boolean mask
```

---

## PART 11: VISUALIZATION

### Matplotlib Basics

```python
import matplotlib.pyplot as plt

plt.figure(figsize=(10,6))
plt.hist(df['col'], bins=30)
plt.title('Histogram')
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.show()

plt.figure()                    # Create new figure
plt.boxplot(df['col'].dropna())
plt.title('Boxplot')
plt.ylabel('Value')             # Add ylabel
plt.show()

plt.plot(df['x'], df['y'])
plt.title('Line Plot')
plt.show()

plt.scatter(df['x'], df['y'])
plt.title('Scatter Plot')
plt.xlabel('X')
plt.ylabel('Y')
plt.show()
```

### Seaborn

```python
import seaborn as sns

sns.scatterplot(x='col1', y='col2', data=df, hue='category')
plt.show()

# Scatterplot with array data
sns.scatterplot(x=X_pca[:,0], y=X_pca[:,1], hue=labels, palette='tab10', s=20)
plt.legend(bbox_to_anchor=(1.02,1))  # Legend outside plot
plt.show()

sns.heatmap(df.corr(), annot=True, cmap='coolwarm')
plt.show()

sns.boxplot(x='cat', y='num', data=df)
plt.show()

sns.pairplot(df[['col1','col2','col3']])
plt.show()

sns.countplot(x='cat', data=df)
plt.show()
```

### Pandas Plotting

```python
df['col'].plot(kind='hist', bins=30)
plt.show()

df['col'].plot(kind='box')
plt.show()

df['cat'].value_counts().plot(kind='bar')
plt.show()

df['cat'].value_counts().plot(kind='pie', autopct='%1.1f%%')
plt.show()

df.plot(x='col1', y='col2', kind='scatter')
plt.show()
```

---

## PART 12: ASSOCIATION RULE MINING

### Prepare Transaction Matrix

```python
# Identify binary columns
trans_cols = [c for c in df.columns if c.startswith('Bought_')]
T = df[trans_cols].astype(bool)
```

### Apriori Algorithm

```python
from mlxtend.frequent_patterns import apriori, association_rules

# Find frequent itemsets
frequent_itemsets = apriori(T, min_support=0.05, use_colnames=True)
print(frequent_itemsets)
print(frequent_itemsets.columns)  # ['support', 'itemsets']
print(frequent_itemsets.sort_values('support', ascending=False))
```

### FP-Growth Algorithm

```python
from mlxtend.frequent_patterns import fpgrowth

frequent_itemsets = fpgrowth(T, min_support=0.05, use_colnames=True)
print(frequent_itemsets)
```

### Generate Association Rules

```python
rules = association_rules(frequent_itemsets, metric='lift', min_threshold=1.0)
print(rules.columns)  # ['antecedents','consequents','support','confidence','lift',...]

# Sort by lift
rules.sort_values('lift', ascending=False)

# Filter rules
rules[rules['lift'] > 2]
rules[rules['confidence'] > 0.7]
rules[rules['support'] > 0.1]

# Display top rules
print(rules.head(10)[['antecedents','consequents','support','confidence','lift']])
```

### Rule Metrics

```python
rules['support']        # P(A ∪ B)
rules['confidence']     # P(B|A)
rules['lift']           # Lift > 1 means positive association
rules['leverage']       # support(A∪B) - support(A)*support(B)
rules['conviction']     # (1-support(B))/(1-confidence)
```

---

## PART 13: CLASSIFICATION - TRAIN/TEST SPLIT

### Split Data

```python
from sklearn.model_selection import train_test_split

X = df.drop(columns=['target'])
y = df['target']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Stratified split (preserve class distribution)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
```

---

## PART 14: DECISION TREE CLASSIFIER

### Build Model

```python
from sklearn.tree import DecisionTreeClassifier

# Gini impurity
clf_gini = DecisionTreeClassifier(criterion='gini', random_state=42)
clf_gini.fit(X_train, y_train)

# Entropy (Information Gain)
clf_entropy = DecisionTreeClassifier(criterion='entropy', random_state=42)
clf_entropy.fit(X_train, y_train)

# With depth limit
clf = DecisionTreeClassifier(criterion='gini', max_depth=5, random_state=42)
clf.fit(X_train, y_train)
```

### Predictions

```python
y_pred = clf.predict(X_test)
y_proba = clf.predict_proba(X_test)
y_proba_class1 = clf.predict_proba(X_test)[:,1]  # Probability for class 1
```

### Model Attributes

```python
clf.classes_                    # Class labels
clf.feature_importances_        # Feature importance
clf.max_depth                   # Tree depth
clf.tree_.node_count            # Number of nodes
```

### Visualize Tree

```python
from sklearn.tree import plot_tree

plt.figure(figsize=(12,8))
plot_tree(clf, max_depth=3, filled=True, feature_names=X.columns, class_names=['No','Yes'])
plt.show()

plot_tree(clf, filled=True, fontsize=10)
plt.show()
```

### Export Tree

```python
from sklearn.tree import export_text
tree_rules = export_text(clf, feature_names=list(X.columns))
print(tree_rules)
```

---

## PART 15: NAIVE BAYES CLASSIFIER

### GaussianNB (Continuous Features)

```python
from sklearn.naive_bayes import GaussianNB

nb = GaussianNB()
nb.fit(X_train, y_train)
y_pred = nb.predict(X_test)
y_proba = nb.predict_proba(X_test)[:,1]
```

### MultinomialNB (Count Features)

```python
from sklearn.naive_bayes import MultinomialNB

nb = MultinomialNB()
nb.fit(X_train, y_train)
```

### BernoulliNB (Binary Features)

```python
from sklearn.naive_bayes import BernoulliNB

nb = BernoulliNB()
nb.fit(X_train, y_train)
```

---

## PART 16: CLASSIFICATION METRICS

### Accuracy

```python
from sklearn.metrics import accuracy_score

acc = accuracy_score(y_test, y_pred)
print(f'Accuracy: {acc:.3f}')
```

### Confusion Matrix

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(y_test, y_pred)
print(cm)
# [[TN FP]
#  [FN TP]]
```

### Classification Report

```python
from sklearn.metrics import classification_report

report = classification_report(y_test, y_pred)
print(report)

report_dict = classification_report(y_test, y_pred, output_dict=True)
print(report_dict)
```

### Precision, Recall, F1

```python
from sklearn.metrics import precision_score, recall_score, f1_score

precision = precision_score(y_test, y_pred)
recall = recall_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred)

print(f'Precision: {precision:.3f}')
print(f'Recall: {recall:.3f}')
print(f'F1-Score: {f1:.3f}')
```

### ROC Curve & AUC

```python
from sklearn.metrics import roc_curve, auc, roc_auc_score

fpr, tpr, thresholds = roc_curve(y_test, y_proba)
roc_auc = auc(fpr, tpr)

print(f'AUC: {roc_auc:.3f}')
print(f'AUC: {roc_auc:.4f}')     # 4 decimal places

# Plot ROC
plt.figure()
plt.plot(fpr, tpr, label=f'AUC = {roc_auc:.2f}')
plt.plot(fpr, tpr, label=f'DT-Gini (AUC = {auc_gini:.2f})')  # Multiple models
plt.plot([0,1], [0,1], 'k--')  # Diagonal
plt.plot([0,1], [0,1], 'k--', label='Random')  # With label
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve')
plt.legend()
plt.show()

# Direct AUC calculation
auc_score = roc_auc_score(y_test, y_proba)
```

---

## PART 17: CLUSTERING - K-MEANS

### Build KMeans

```python
from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=3, random_state=42)
labels = kmeans.fit_predict(X)

# Alternative
kmeans.fit(X)
labels = kmeans.labels_

# With n_init parameter
km = KMeans(n_clusters=k, random_state=42, n_init=10)
km.fit(X)

# One-liner fit and get labels
km = KMeans(n_clusters=k, random_state=42, n_init=10).fit(X)
labels = km.labels_
```

### KMeans Attributes

```python
kmeans.cluster_centers_         # Centroid coordinates
kmeans.labels_                  # Cluster assignment
kmeans.inertia_                 # Within-cluster sum of squares
kmeans.n_iter_                  # Number of iterations
```

### Elbow Method

```python
inertias = []
K_range = range(2, 11)
k_range = range(2,9)  # Alternative

for k in K_range:
    km = KMeans(n_clusters=k, random_state=42, n_init=10)
    km.fit(X)
    inertias.append(km.inertia_)

plt.plot(list(K_range), inertias, '-o')
plt.xlabel('Number of Clusters (k)')
plt.ylabel('Inertia')
plt.title('Elbow Method')
plt.show()

# Inline plotting (compact style)
plt.figure(); plt.plot(list(k_range), inertias, '-o'); plt.title('Elbow (Inertia)'); plt.xlabel('k'); plt.ylabel('Inertia'); plt.show()
```

### Silhouette Score

```python
from sklearn.metrics import silhouette_score

sil_scores = []
for k in range(2, 11):
    km = KMeans(n_clusters=k, random_state=42)
    labels = km.fit_predict(X)
    sil = silhouette_score(X, labels)
    sil_scores.append(sil)

plt.plot(range(2,11), sil_scores, '-o')
plt.xlabel('k')
plt.ylabel('Silhouette Score')
plt.title('Silhouette vs k')
plt.show()

# Inline plotting (compact style)
plt.figure(); plt.plot(list(k_range), sil_scores, '-o'); plt.title('Silhouette vs k'); plt.xlabel('k'); plt.ylabel('Silhouette'); plt.show()

# For single model
sil = silhouette_score(X, kmeans.labels_)
print(f'Silhouette: {sil:.3f}')
```

### Silhouette Samples

```python
from sklearn.metrics import silhouette_samples

silhouette_vals = silhouette_samples(X, labels)
# Returns silhouette coefficient for each sample
```

---

## PART 18: PCA FOR VISUALIZATION

### Apply PCA

```python
from sklearn.decomposition import PCA

pca = PCA(n_components=2, random_state=42)
X_pca = pca.fit_transform(X)

# Alternative: fit then transform
pca = PCA(n_components=2, random_state=42).fit(X)
X_pca = pca.transform(X)

print('Explained variance:', pca.explained_variance_ratio_)
print('Total variance explained:', pca.explained_variance_ratio_.sum())
```

### Visualize Clusters in 2D

```python
import seaborn as sns

plt.figure(figsize=(8,6))
sns.scatterplot(x=X_pca[:,0], y=X_pca[:,1], hue=labels, palette='tab10', s=30)
plt.title('KMeans Clusters (PCA 2D)')
plt.xlabel('PC1')
plt.ylabel('PC2')
plt.legend(title='Cluster', bbox_to_anchor=(1.02,1))
plt.show()

# Alternative compact styles
sns.scatterplot(x=Xc_2[:,0], y=Xc_2[:,1], hue=labels_k, palette='tab10', s=20)
plt.figure(figsize=(8,6)); sns.scatterplot(x=Xc_2[:,0], y=Xc_2[:,1], hue=labels_k, palette='tab10', s=20); plt.title(f'KMeans clusters (k={best_k}) - PCA 2D'); plt.legend(bbox_to_anchor=(1.02,1)); plt.show()
```

---

## PART 19: HIERARCHICAL CLUSTERING (AGNES)

### Agglomerative Clustering

```python
from sklearn.cluster import AgglomerativeClustering

agg = AgglomerativeClustering(n_clusters=3, linkage='ward')
labels_agg = agg.fit_predict(X)

# Linkage options: 'ward', 'complete', 'average', 'single'
agg_complete = AgglomerativeClustering(n_clusters=3, linkage='complete')
labels_complete = agg_complete.fit_predict(X)
```

### Dendrogram

```python
from scipy.cluster.hierarchy import linkage, dendrogram

# Sample data for speed
X_sample = X[:300] if len(X) > 300 else X
n_sample = min(300, X.shape[0])  # Alternative
X_sample = X[:n_sample]
X_sample = Xc_arr[:n_sample]  # Alternative variable

# Linkage matrix
Z = linkage(X_sample, method='ward')

# Plot dendrogram
plt.figure(figsize=(10,5))
dendrogram(Z, truncate_mode='level', p=5)
plt.figure(figsize=(10,4))  # Different size
dendrogram(Z, truncate_mode='level', p=5)
plt.title('Hierarchical Clustering Dendrogram')
plt.title('AGNES Dendrogram (Ward)')
plt.xlabel('Sample Index')
plt.ylabel('Distance')
plt.show()

# Inline compact style
plt.figure(figsize=(10,4)); dendrogram(Z, truncate_mode='level', p=5); plt.title('AGNES Dendrogram (Ward)'); plt.show()

# Methods: 'ward', 'complete', 'average', 'single'
```

### Distance Metrics

```python
from scipy.spatial.distance import pdist, squareform

# Pairwise distances
distances = pdist(X_sample, metric='euclidean')
dist_matrix = squareform(distances)

# Metrics: 'euclidean', 'manhattan', 'cosine', 'correlation'
```

---

## PART 20: DBSCAN CLUSTERING

### K-Distance Graph

```python
from sklearn.neighbors import NearestNeighbors

# Conditional min_samples based on data size
min_samples = 10 if X.shape[0] >= 100 else 5
min_samples = 10 if Xc_arr.shape[0] >= 100 else 5  # Alternative variable name

neighbors = NearestNeighbors(n_neighbors=min_samples)
neighbors.fit(X)
distances, indices = neighbors.kneighbors(X)
dists, idxs = neighbors.kneighbors(X)  # Alternative names

# Sort distances to k-th neighbor
k_distances = np.sort(distances[:, -1])
kdist = np.sort(dists[:, -1])  # Alternative name

plt.figure()
plt.plot(k_distances)
plt.plot(kdist)  # Alternative
plt.title('K-Distance Graph')
plt.title('K-distance graph')  # lowercase variant
plt.xlabel('Points (sorted)')
plt.xlabel('Points sorted')  # Alternative
plt.ylabel(f'{min_samples}-th Nearest Neighbor Distance')
plt.ylabel('Distance')  # Simplified
plt.show()

# Choose eps from elbow in this plot
eps = np.percentile(k_distances, 95)
eps = float(np.percentile(kdist, 95))  # With float conversion
```

### DBSCAN

```python
from sklearn.cluster import DBSCAN

dbscan = DBSCAN(eps=0.5, min_samples=10)
labels_db = dbscan.fit_predict(X)

# Attributes
dbscan.labels_                  # Cluster labels (-1 = noise)
dbscan.core_sample_indices_     # Core point indices
```

### Analyze Results

```python
n_clusters = len(set(labels_db)) - (1 if -1 in labels_db else 0)
num_clusters_db = len(set(labels_db)) - (1 if -1 in labels_db else 0)
n_noise = list(labels_db).count(-1)
n_noise = int((labels_db==-1).sum())  # Alternative

print(f'Clusters: {n_clusters}')
print(f'Noise points: {n_noise}')
print('DBSCAN eps=', eps, 'clusters=', num_clusters_db, 'noise=', int((labels_db==-1).sum()))

# Core, border, noise classification
core_samples_mask = np.zeros_like(labels_db, dtype=bool)
core_samples_mask[dbscan.core_sample_indices_] = True

# Silhouette (excluding noise)
if n_clusters > 1:
    sil = silhouette_score(X[labels_db != -1], labels_db[labels_db != -1])
    print(f'Silhouette: {sil:.3f}')
```

### Visualize DBSCAN

```python
plt.figure()
sns.scatterplot(x=X_pca[:,0], y=X_pca[:,1], hue=labels_db, palette='tab20', s=30)
plt.title('DBSCAN Clustering (noise = -1)')
plt.legend(bbox_to_anchor=(1.02,1))
plt.show()

# Inline compact style
plt.figure(figsize=(8,6)); sns.scatterplot(x=Xc_2[:,0], y=Xc_2[:,1], hue=labels_db, palette='tab20', s=20); plt.title('DBSCAN clusters (noise=-1)'); plt.legend(bbox_to_anchor=(1.02,1)); plt.show()
```

---

## PART 21: ADDITIONAL CLUSTERING METRICS

### Davies-Bouldin Index (lower is better)

```python
from sklearn.metrics import davies_bouldin_score

db_score = davies_bouldin_score(X, labels)
print(f'Davies-Bouldin: {db_score:.3f}')
```

### Calinski-Harabasz Score (higher is better)

```python
from sklearn.metrics import calinski_harabasz_score

ch_score = calinski_harabasz_score(X, labels)
print(f'Calinski-Harabasz: {ch_score:.3f}')
```

---

## PART 22: NUMPY OPERATIONS (QUICK REFERENCE)

### Array Creation

```python
np.array([1,2,3])
np.zeros(10)
np.zeros_like(arr)              # Array of zeros with same shape
np.zeros_like(labels_db, dtype=bool)  # With specific dtype
np.ones((3,3))
np.arange(0, 10, 2)             # [0,2,4,6,8]
np.linspace(0, 1, 5)            # 5 points from 0 to 1
```

### DataFrame to Array Conversion

```python
df.values                       # Convert to numpy array
df['col'].values                # Column to array
df[num_cols].values             # Multiple columns to array
df[num_cols].mean().values      # Get values from Series
df[num_cols].mean().values[:5]  # First 5 values

# Safe conversion with try-except
try:
    Xc_arr = Xc.values
except Exception:
    Xc_arr = Xc
```

### Statistics

```python
np.mean(arr)
np.median(arr)
np.std(arr)
np.var(arr)
np.min(arr)
np.max(arr)
np.sum(arr)
np.percentile(arr, 50)
np.quantile(arr, 0.75)
```

### Logical Operations

```python
arr[arr > 0]
np.where(arr > 0, 1, 0)
(arr > 5) & (arr < 10)
np.any(arr > 0)
np.all(arr > 0)
```

### Math

```python
np.sqrt(arr)
np.log(arr)
np.exp(arr)
np.abs(arr)
np.clip(arr, 0, 10)
```

### Array Manipulation

```python
arr.reshape(3, 3)
arr.ravel()                     # Flatten to 1D
arr.flatten()
np.concatenate([arr1, arr2])
np.stack([arr1, arr2], axis=0)
np.unique(arr)
np.argmax(arr)                  # Index of maximum value
np.argmin(arr)                  # Index of minimum value
best_k = list(k_range)[int(np.argmax(sil_scores))]  # Get best value
set(labels)                     # Unique values as set
len(set(labels))                # Count unique values
```

### Python List Operations

```python
list(range(2, 11))              # Convert range to list
my_list.remove('item')          # Remove item from list
list(arr)                       # Convert array/iterable to list
list(k_range)                   # Convert range to list
```

---
