# Bank Customer Churn Prediction - Complete Project Guide

## 📋 PROBLEM STATEMENT

**What is the problem?**
A bank wants to predict which customers are likely to leave (churn) the bank based on their characteristics and behavior. If the bank can identify potential churners in advance, they can take proactive measures like offering special discounts, personalized services, or better terms to retain them.

**Why is this important?**
- It costs 5-25x more to acquire a new customer than to retain an existing one
- Retaining customers is critical for business sustainability
- Early intervention can prevent customer loss

**What are we predicting?**
A binary classification problem: Will a customer churn (leave the bank) or not?
- Output: 1 = Customer will churn
- Output: 0 = Customer will stay

---

## 🏗️ PROJECT ARCHITECTURE

## What is a CSV File?
CSV stands for Comma-Separated Values

It's a simple text file format that stores tabular data (data organized in rows and columns), similar to an Excel spreadsheet.



```
bank churn/
├── Data & Preprocessing
│   └── Churn_Modelling[1].csv          → Raw dataset with customer information
│
├── Model Development (Training)
│   └── experiments.ipynb               → Data preprocessing + Model training
│
├── Model Artifacts (Saved files)
│   ├── model.h5                        → Trained ANN model
│   ├── label_encoder_gender.pkl        → Encoding for Gender column
│   ├── onehot_encoder_geo.pkl          → Encoding for Geography column
│   └── scaler.pkl                      → Feature scaler for normalization
│
├── Model Usage (Inference)
│   ├── app.py                          → Streamlit web app for predictions
│   └── prediction.ipynb                → Manual prediction examples
│
├── Configuration
│   ├── requirements.txt                → Python dependencies
│   ├── runtime.txt                     → Python version (3.11)
│   └── render.yaml                     → Deployment configuration
│
└── Logs
    └── logs/                           → TensorBoard training logs
```

---

## 🔄 DATA FLOW DIAGRAM

```
┌─────────────────────────────────────────────────────────────────┐
│                    TRAINING PHASE                                │
└─────────────────────────────────────────────────────────────────┘

Churn_Modelling[1].csv (Raw Data with 10,000 customers)
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 1: DATA LOADING (experiments.ipynb)│
│ • Read CSV file                        │
│ • Examine dataset structure            │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 2: DATA PREPROCESSING              │
│ • Drop irrelevant columns:             │
│   - RowNumber, CustomerId, Surname     │
│ • Label Encode: Gender (M→1, F→0)     │
│ • One-Hot Encode: Geography            │
│   (France→[1,0,0], Germany→[0,1,0]...) │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 3: SAVE ENCODERS (for later use)  │
│ • label_encoder_gender.pkl             │
│ • onehot_encoder_geo.pkl               │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 4: FEATURE SCALING                │
│ • Split: 80% train, 20% test           │
│ • StandardScaler: Normalize all values │
│ • Save scaler for consistency          │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 5: BUILD NEURAL NETWORK           │
│ Input Layer: 12 features               │
│ Hidden Layer 1: 64 neurons (ReLU)      │
│ Hidden Layer 2: 32 neurons (ReLU)      │
│ Output Layer: 1 neuron (Sigmoid)       │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 6: MODEL TRAINING                 │
│ • Optimizer: Adam (lr=0.01)            │
│ • Loss: Binary Crossentropy            │
│ • Callbacks:                           │
│   - EarlyStopping (prevent overfitting)│
│   - TensorBoard (visualize training)   │
│ • Epochs: 100 (with early stop)        │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 7: SAVE MODEL                     │
│ • model.h5 (trained ANN)               │
└────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    PREDICTION PHASE                              │
└─────────────────────────────────────────────────────────────────┘

Customer Input (e.g., new customer profile)
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 1: LOAD ALL ARTIFACTS             │
│ • Load model.h5                        │
│ • Load all encoders and scaler         │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 2: ENCODE CATEGORICAL FEATURES    │
│ • Gender → encoded number              │
│ • Geography → one-hot encoded          │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 3: SCALE NUMERICAL FEATURES       │
│ • Use saved scaler                     │
│ • Normalize all values                 │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 4: MAKE PREDICTION                │
│ • Feed to model                        │
│ • Get probability (0-1)                │
└────────────────────────────────────────┘
        │
        ▼
┌────────────────────────────────────────┐
│ STEP 5: INTERPRET RESULT               │
│ • Prob > 0.5 → Will Churn              │
│ • Prob ≤ 0.5 → Will Stay               │
└────────────────────────────────────────┘
```

---

## 📁 FILE-BY-FILE EXPLANATION

### 1. **Churn_Modelling[1].csv** (Raw Dataset)
**Purpose:** Contains historical customer data with churn labels

**Structure (11 columns):**
- `RowNumber` - Index (dropped)
- `CustomerId` - Customer ID (dropped)
- `Surname` - Customer name (dropped)
- `CreditScore` - Customer's credit score (numerical)
- `Geography` - Country: France, Germany, Spain (categorical)
- `Gender` - Male or Female (categorical)
- `Age` - Customer age (numerical)
- `Tenure` - Years as customer (numerical)
- `Balance` - Account balance (numerical)
- `NumOfProducts` - Number of products used (numerical)
- `HasCrCard` - Has credit card: 0/1 (binary)
- `IsActiveMember` - Active member: 0/1 (binary)
- `EstimatedSalary` - Estimated annual salary (numerical)
- `Exited` - Target: Churned (1) or Not (0) (binary label)

**Why:** This is the training data that teaches the model to recognize churn patterns

---

### 2. **experiments.ipynb** (Model Development)
**Purpose:** End-to-end ML pipeline: data prep, training, and model saving

**Key Sections:**

#### Cell 1: Import Libraries
```python
Imports: pandas, sklearn, pickle, tensorflow
```
- `pandas`: Data manipulation
- `sklearn`: Preprocessing (encoding, scaling, splitting)
- `pickle`: Serialize Python objects
- `tensorflow`: Deep learning framework

#### Cells 2-3: Data Loading & Cleaning
```python
1. Load CSV
2. Drop irrelevant columns (RowNumber, CustomerId, Surname)
```
**Why:** Remove non-predictive information to reduce noise

#### Cells 4-9: Categorical Encoding
```python
Gender: LabelEncoder
  → Male = 1, Female = 0

Geography: OneHotEncoder
  → France = [1, 0, 0]
  → Germany = [0, 1, 0]
  → Spain = [0, 0, 1]
```
**Why:** Neural networks need numerical inputs, not text

#### Cells 10: Save Encoders
```python
Save to pickle files:
- label_encoder_gender.pkl
- onehot_encoder_geo.pkl
```
**Why:** Ensure same encoding for predictions later

#### Cells 11-13: Feature Scaling & Train-Test Split
```python
X (features): All columns except 'Exited'
y (target): 'Exited' column

80% Training → 10,000 × 0.8 = 8,000 samples
20% Testing → 10,000 × 0.2 = 2,000 samples

StandardScaler: Scale all values to mean=0, std=1
```
**Why:** Neural networks train faster and better on normalized data

#### Cells 14-16: Build ANN Model
```python
Sequential Model:
├── Input: 12 features
├── Dense(64, relu): 64 neurons with ReLU activation
├── Dense(32, relu): 32 neurons with ReLU activation
└── Dense(1, sigmoid): 1 neuron with Sigmoid activation (0-1 probability)
```
**Why:**
- ReLU introduces non-linearity (captures complex patterns)
- Sigmoid outputs probability (0-1) for binary classification
- Layer sizes decrease: 12 → 64 → 32 → 1 (pyramid shape)

#### Cells 17-20: Compile Model
```python
Optimizer: Adam (learning_rate=0.01)
Loss: BinaryCrossentropy (for binary classification)
Metrics: Accuracy
```
**Why:** Adam adapts learning rate automatically; Binary Crossentropy measures prediction error

#### Cells 21-24: Training Setup
```python
EarlyStopping: Stop if validation loss doesn't improve for 5 epochs
TensorBoard: Visualize training progress
```
**Why:** Prevent overfitting and monitor model learning

#### Cells 25-26: Train Model
```python
Fit on 8,000 training samples
Validate on 2,000 test samples
Max 100 epochs (stops early if no improvement)
```

#### Cells 27-29: Save & Visualize
```python
Save: model.h5
TensorBoard: View training curves
```

---

### 3. **model.h5** (Trained Neural Network)
**Purpose:** The fully trained neural network ready for predictions

**Contains:**
- All 3 layers with weights and biases
- Architecture (12 → 64 → 32 → 1)
- Optimized parameters from training

**Why:** Load this instead of retraining each time

---

### 4. **label_encoder_gender.pkl & onehot_encoder_geo.pkl**
**Purpose:** Serialize the encoding objects for consistent transformation

**Usage:**
```python
Original: "Male" → Encoded: 1
Original: "Female" → Encoded: 0

Original: "France" → Encoded: [1, 0, 0]
Original: "Germany" → Encoded: [0, 1, 0]
Original: "Spain" → Encoded: [0, 0, 1]
```

**Why:** Must use exact same encoding during prediction

---

### 5. **scaler.pkl** (StandardScaler)
**Purpose:** Save the scaling parameters from training

**Usage:**
```python
For new customer: (value - training_mean) / training_std
Ensures: Values are on same scale as training data
```

**Why:** Without proper scaling, model predictions fail

---

### 6. **prediction.ipynb** (Making Predictions)
**Purpose:** Example notebook showing how to use trained model for predictions

**Workflow:**

#### Cells 1-2: Load Model & Artifacts
```python
Load:
- model.h5
- label_encoder_gender.pkl
- onehot_encoder_geo.pkl
- scaler.pkl
```

#### Cell 3: Create Input Data
```python
Example customer:
- CreditScore: 600
- Geography: France
- Gender: Male
- Age: 40
- Tenure: 3
- Balance: 60,000
- NumOfProducts: 2
- HasCrCard: 1
- IsActiveMember: 1
- EstimatedSalary: 50,000
```

#### Cells 4-6: Encode Geography & Gender
```python
Geography: Transform to [1, 0, 0] (France)
Gender: Transform to 1 (Male)
```

#### Cell 7: Combine Features
```python
Concatenate all features into one row
Order must match training data
```

#### Cell 8: Scale Data
```python
Apply saved scaler to normalize values
```

#### Cell 9: Make Prediction
```python
Output: Probability (0-1)
Example: 0.72 (72% likely to churn)
```

#### Cell 10: Interpret Result
```python
If probability > 0.5 → "Will Churn"
If probability ≤ 0.5 → "Will Stay"
```

---

### 7. **app.py** (Streamlit Web Application)
**Purpose:** Interactive web interface for making predictions

**Flow:**
```
1. User selects/inputs customer details via Streamlit widgets
   - Geography: selectbox
   - Gender: selectbox
   - Age: slider (18-92)
   - Balance: number input
   - Credit Score: number input
   - Estimated Salary: number input
   - Tenure: slider (0-10)
   - Num of Products: slider (1-4)
   - Has Credit Card: selectbox (0/1)
   - Is Active Member: selectbox (0/1)

2. Prepare data (same as prediction.ipynb)

3. Encode categorical features

4. Scale numerical features

5. Model makes prediction

6. Display result with color:
   - Red (error): Customer likely to churn
   - Green (success): Customer will stay
```

**Why:** Non-technical users can use the model without coding

---

### 8. **requirements.txt** (Dependencies)
```
tensorflow==2.16.1    → Deep learning framework
pandas                → Data manipulation
numpy                 → Numerical operations
scikit-learn          → Preprocessing & ML utilities
tensorboard           → Training visualization
matplotlib            → Plotting (if needed)
streamlit             → Web app framework
```

**Why:** Ensures reproducibility - exact package versions specified

---

### 9. **runtime.txt** (Python Version)
```
python-3.11
```
**Why:** Specifies Python 3.11 for deployment consistency

---

### 10. **render.yaml** (Deployment Config)
**Purpose:** Configuration for deploying to Render cloud platform

**Why:** Automates deployment process with correct settings

---

## 🧠 KEY CONCEPTS EXPLAINED

### Binary Classification
- **What:** Predicting one of two outcomes (Churn or No Churn)
- **Output:** Probability between 0 and 1
- **Threshold:** 0.5 (prob > 0.5 → Churn)

### Label Encoding (Gender)
- **What:** Convert categorical text to numbers
- **Male** → 1, **Female** → 0
- **Use Case:** Binary categories
- **Risk:** Model might think 1 > 0, but they're just labels

### One-Hot Encoding (Geography)
- **What:** Convert multi-category text to binary columns
- **France** → [1, 0, 0]
- **Germany** → [0, 1, 0]
- **Spain** → [0, 0, 1]
- **Why:** Avoids false ordering relationships

### StandardScaler
- **What:** Normalize features to mean=0, std=1
- **Formula:** (value - mean) / std_dev
- **Why:** Neural networks train faster and more stable

### Train-Test Split (80-20)
- **What:** Divide data into training (80%) and testing (20%)
- **Why:** Test on unseen data to measure real performance

### Neural Network Architecture
```
Input (12) → Hidden1 (64) → Hidden2 (32) → Output (1)
```
- **More neurons:** Better captures complex patterns
- **Fewer layers:** Prevents overfitting
- **ReLU:** Activation function (introduces non-linearity)
- **Sigmoid:** Output activation (produces probability 0-1)

### Binary Crossentropy Loss
- **What:** Measures how wrong predictions are (error)
- **Range:** 0 (perfect) to ∞ (worst)
- **Why:** Standard for binary classification

### Adam Optimizer
- **What:** Algorithm that updates weights to minimize loss
- **Learning Rate 0.01:** Controls step size
- **Why:** Adaptive, efficient, works well in practice

### Early Stopping
- **What:** Stop training if validation loss doesn't improve
- **Patience: 5:** Wait 5 epochs before stopping
- **Why:** Prevent overfitting (model memorizing training data)

### TensorBoard
- **What:** Visualizes training metrics over epochs
- **Shows:** Loss curves, accuracy, validation performance
- **Why:** Understand if model is learning properly

---

## 📊 DATA FLOW SUMMARY

| Stage | Input | Process | Output |
|-------|-------|---------|--------|
| **Load** | CSV file | Read CSV | DataFrame |
| **Clean** | DataFrame | Drop columns | Clean DataFrame |
| **Encode** | Categorical columns | Label/OneHot encode | Numerical DataFrame |
| **Scale** | Numerical values | StandardScaler | Normalized values |
| **Split** | Dataset | Train-test split | X_train, X_test, y_train, y_test |
| **Train** | Training data | Backprop algorithm | Trained model |
| **Predict** | New customer | Pass through network | Probability (0-1) |
| **Interpret** | Probability | Compare to 0.5 | Churn/No-Churn |

---

## 🚀 HOW TO USE THIS PROJECT

### For Training (experiments.ipynb):
1. Ensure `Churn_Modelling[1].csv` exists
2. Run all cells sequentially
3. Model and encoders are saved automatically

### For Single Predictions (prediction.ipynb):
1. Modify `input_data` dictionary with customer details
2. Run all cells
3. See prediction and interpretation

### For Interactive Web App (app.py):
```bash
streamlit run app.py
```
1. Open browser to localhost:8501
2. Fill in customer details
3. Click to get prediction

---

## 🔍 WHAT TO STUDY NEXT

1. **Data:** How many customers churned? Any imbalances?
2. **Features:** Which features most influence churn?
3. **Model Performance:** Accuracy, Precision, Recall, ROC-AUC
4. **Visualization:** Loss curves, feature importance, confusion matrix
5. **Deployment:** How to host this on cloud (Render, Heroku, AWS)
6. **Improvements:** Hyperparameter tuning, different architectures, ensemble models

---

## 💡 KEY TAKEAWAYS

✅ **Problem:** Predict customer churn early  
✅ **Data:** 10,000 customer records with 14 features  
✅ **Method:** Artificial Neural Network (ANN)  
✅ **Process:** Load → Preprocess → Train → Save → Predict  
✅ **Result:** Probability prediction (0-1) with threshold 0.5  
✅ **Deployment:** Streamlit web app for user-friendly predictions  

---

This project demonstrates the complete ML lifecycle: **Data → Model → Deployment**
