# Bank Churn Project - Quick Reference Guide

## 🎯 Project Summary (One-Liner)
**Build a machine learning model to predict which bank customers will leave (churn) using customer data and a trained neural network.**

---

## 📊 Problem Context

| Aspect | Details |
|--------|---------|
| **Problem** | Customer churn prediction |
| **Type** | Binary Classification (Churn vs No-Churn) |
| **Dataset** | 10,000 customers with 14 features |
| **Output** | Probability (0-1) and classification |
| **Threshold** | 0.5 (> 0.5 = Churn, ≤ 0.5 = Stay) |

---

## 📁 File Structure & Purpose

### Core Files

```
1. Churn_Modelling[1].csv
   └─ Raw training data (10,000 rows × 14 columns)

2. experiments.ipynb
   └─ Training pipeline
     ├─ Load and explore data
     ├─ Preprocess and encode
     ├─ Build neural network
     ├─ Train model
     └─ Save artifacts

3. prediction.ipynb
   └─ Inference example
     ├─ Load trained model
     ├─ Example customer input
     └─ Make and display prediction

4. app.py
   └─ Web application
     ├─ User-friendly interface
     └─ Interactive predictions (Streamlit)

5. model.h5
   └─ Trained neural network (saved model)

6. Pickle files (Encoders & Scaler)
   ├─ label_encoder_gender.pkl
   ├─ onehot_encoder_geo.pkl
   └─ scaler.pkl
```

---

## 🔄 Three Main Phases

### Phase 1: Data Preparation (experiments.ipynb)
```
CSV Data
  ↓
Load & Explore
  ↓
Drop irrelevant columns (RowNumber, CustomerId, Surname)
  ↓
Encode categorical (Gender: LabelEncoder, Geography: OneHotEncoder)
  ↓
Save encoders to pickle files
  ↓
Normalize numerical values (StandardScaler)
  ↓
Split: 80% train, 20% test
  ↓
Save scaler to pickle file
```

### Phase 2: Model Training (experiments.ipynb)
```
Training Data (8,000 samples)
  ↓
Build ANN: 12 inputs → 64 neurons → 32 neurons → 1 output
  ↓
Compile: Adam optimizer + Binary Crossentropy loss
  ↓
Train: 100 epochs (stops early if no improvement)
  ↓
Save: model.h5
```

### Phase 3: Prediction (prediction.ipynb or app.py)
```
New Customer Input
  ↓
Load model & encoders/scaler
  ↓
Encode categorical features (same as training)
  ↓
Normalize numerical features (same as training)
  ↓
Get model prediction (probability)
  ↓
Interpret result (0.5 threshold)
  ↓
Display: "Will Churn" or "Will Stay"
```

---

## 🔑 Key Preprocessing Steps

### 1. Drop Irrelevant Columns
| Column | Reason to Drop |
|--------|---|
| RowNumber | Just an index |
| CustomerId | Unique ID, no pattern |
| Surname | Name doesn't predict behavior |

### 2. Categorical Encoding
```
Gender (2 values):
├─ Method: LabelEncoder
├─ Male → 1
└─ Female → 0

Geography (3 values):
├─ Method: OneHotEncoder
├─ France → [1, 0, 0]
├─ Germany → [0, 1, 0]
└─ Spain → [0, 0, 1]
```

### 3. Numerical Scaling
```
StandardScaler:
├─ Formula: (value - mean) / std_dev
├─ Result: Values centered at 0, spread of 1
└─ Why: Neural networks train faster on normalized data
```

### 4. Train-Test Split
```
Total Data: 10,000
├─ Training (80%): 8,000 samples
└─ Testing (20%): 2,000 samples
```

---

## 🧠 Neural Network Architecture

```
INPUT LAYER (12 neurons)
├─ CreditScore
├─ Geography_France
├─ Geography_Germany
├─ Geography_Spain
├─ Gender (encoded)
├─ Age
├─ Tenure
├─ Balance
├─ NumOfProducts
├─ HasCrCard
├─ IsActiveMember
└─ EstimatedSalary
  ↓ [Dense with ReLU]
HIDDEN LAYER 1 (64 neurons)
  ↓ [Dense with ReLU]
HIDDEN LAYER 2 (32 neurons)
  ↓ [Dense with Sigmoid]
OUTPUT LAYER (1 neuron)
└─ Probability (0-1)
```

**Architecture Breakdown:**
- **Layer 1→2:** 12 × 64 = 768 connections
- **Layer 2→3:** 64 × 32 = 2,048 connections
- **Layer 3→Output:** 32 × 1 = 32 connections
- **Total parameters:** ~100,000+

---

## ⚙️ Model Configuration

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Optimizer | Adam (lr=0.01) | Update weights intelligently |
| Loss Function | Binary Crossentropy | Measure prediction error |
| Metric | Accuracy | Monitor performance |
| Activation (Hidden) | ReLU | Introduce non-linearity |
| Activation (Output) | Sigmoid | Produce probability (0-1) |
| Epochs | 100 | Max training iterations |
| EarlyStopping | patience=5 | Stop if no improvement |
| Validation Split | 20% | Evaluate on unseen data |

---

## 📊 Input Features (12 Total)

| Feature | Type | Example |
|---------|------|---------|
| CreditScore | Numerical | 600-850 |
| Geography_France | Binary | 1 or 0 |
| Geography_Germany | Binary | 1 or 0 |
| Geography_Spain | Binary | 1 or 0 |
| Gender | Binary | 0 (Female) or 1 (Male) |
| Age | Numerical | 18-92 |
| Tenure | Numerical | 0-10 years |
| Balance | Numerical | 0-250,000 |
| NumOfProducts | Categorical | 1-4 products |
| HasCrCard | Binary | 0 or 1 |
| IsActiveMember | Binary | 0 or 1 |
| EstimatedSalary | Numerical | 11,000-200,000 |

---

## 🎯 Output Interpretation

```
Model Output: Probability (0 to 1)

0.0 ─────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────── 1.0
         0.1  0.2  0.3  0.4  0.5  0.6  0.7  0.8  0.9
         
         Will Stay ──── Threshold (0.5) ──── Will Churn

Examples:
0.15 → 15% churn probability → "Will NOT churn" (≤ 0.5)
0.72 → 72% churn probability → "WILL churn" (> 0.5)
0.50 → 50% churn probability → Edge case (≤ 0.5, so "Will NOT churn")
```

---

## 📈 Performance Metrics (What to Check)

### Training Phase
```
Epoch 1:   Loss=0.70, Accuracy=60%, Val_Loss=0.68
Epoch 10:  Loss=0.40, Accuracy=82%, Val_Loss=0.42
Epoch 20:  Loss=0.30, Accuracy=88%, Val_Loss=0.35
...
Epoch 45:  Loss=0.25, Accuracy=91%, Val_Loss=0.28
Epoch 46:  Loss=0.25, Accuracy=91%, Val_Loss=0.29 (Stopped - no improvement)
```

### Key Indicators
- **Decreasing loss** → Model learning
- **Increasing accuracy** → Better predictions
- **Val_loss ≈ Training loss** → Good generalization (not overfitting)
- **EarlyStopping triggered** → Prevented overfitting

---

## 🚀 How to Run

### Training (One-time)
```bash
# Run all cells in experiments.ipynb
# Creates: model.h5, label_encoder_gender.pkl, onehot_encoder_geo.pkl, scaler.pkl
```

### Prediction (Jupyter)
```bash
# Run all cells in prediction.ipynb
# Modify input_data dictionary as needed
# View prediction in last cell output
```

### Web App (Interactive)
```bash
streamlit run app.py
# Opens at http://localhost:8501
# Fill form and get instant predictions
```

---

## 🔍 Decision Points During Workflow

### When Preprocessing
```
Q: Why drop RowNumber/CustomerId?
A: They're unique identifiers, not patterns

Q: Why use OneHotEncoder for Geography?
A: Prevents false ordering (France≠Germany≠Spain are categories, not rankings)

Q: Why StandardScaler?
A: Neural nets train faster on normalized data with similar scales
```

### When Building Model
```
Q: Why 64→32→1 neurons?
A: Pyramid shape: gradually compress information
   More neurons = more capacity to learn patterns

Q: Why ReLU in hidden layers?
A: Introduces non-linearity, enables learning complex relationships

Q: Why Sigmoid output?
A: Squashes output to 0-1 range (probability)
```

### When Training
```
Q: Why EarlyStopping?
A: Stop when model stops improving (prevent overfitting)

Q: Why validate on test set?
A: Ensure model works on unseen data (honest evaluation)

Q: Why save model?
A: Reuse without retraining (training takes time/resources)
```

---

## 🛠️ Common Tasks

### Add New Customer Data
```python
# In prediction.ipynb, Cell 3:
input_data = {
    'CreditScore': YOUR_CREDIT_SCORE,
    'Geography': 'France/Germany/Spain',
    'Gender': 'Male/Female',
    'Age': YOUR_AGE,
    ...
}
# Run all cells below to get prediction
```

### Change Decision Threshold
```python
# In prediction.ipynb, last cell:
threshold = 0.6  # Instead of 0.5

if prediction_probs > threshold:
    print('High churn risk')
else:
    print('Low churn risk')
```

### Modify Model Architecture
```python
# In experiments.ipynb, Cell 12:
model = Sequential([
    Dense(128, activation='relu', input_shape=(X_train.shape[1],)),  # More neurons
    Dense(64, activation='relu'),   # New layer
    Dense(32, activation='relu'),
    Dense(1, activation='sigmoid')
])
# Run training cells again
```

---

## 📚 Understanding the Pickle Files

```
pickle = Python's serialization format

Three main files:

1. label_encoder_gender.pkl
   ├─ Stores: Male↔1, Female↔0 mapping
   └─ Used: When new customer comes, encode same way
   
2. onehot_encoder_geo.pkl
   ├─ Stores: France↔[1,0,0], Germany↔[0,1,0], Spain↔[0,0,1]
   └─ Used: When new customer comes, encode same way
   
3. scaler.pkl
   ├─ Stores: Training data mean and std_dev
   └─ Used: (new_value - training_mean) / training_std
```

**Why Important:**
```
Training:
    "Male" encoded with label_encoder_gender.pkl → 1
Prediction:
    Must use SAME label_encoder_gender.pkl
    If use different encoder → "Male" → 0 (WRONG!)
    Model gives wrong prediction
```

---

## ❓ FAQ

**Q: What if a customer has different features?**
A: Model expects exactly 12 features in exact order. Missing features = error.

**Q: Can I change the threshold?**
A: Yes! 0.5 is default but not fixed. 0.6 = stricter, 0.4 = lenient.

**Q: What if model says 0.50 exactly?**
A: Depends on >= vs > comparison. Currently: ≤0.5 = No Churn.

**Q: Can I add new features?**
A: Yes, but must retrain model with new feature data.

**Q: Why 80-20 split?**
A: Standard practice. Could use 75-25, 70-30, etc.

**Q: Can I deploy this?**
A: Yes! `app.py` is Streamlit app, can deploy to Heroku/Render/AWS.

**Q: How to improve accuracy?**
A: Add features, try different architecture, tune hyperparameters, use more data.

---

## 🧪 Quick Testing Checklist

- [ ] Can load model.h5 successfully
- [ ] Can unpickle all 3 pickle files
- [ ] Can run prediction.ipynb without errors
- [ ] Can run app.py without errors
- [ ] Can input customer data in app
- [ ] Get sensible probability output (0-1)
- [ ] Threshold logic works (>0.5 = Churn)

---

## 📖 Learning Resources Within Project

1. **Understand Problem:** This Quick Reference
2. **Understand Flow:** PROJECT_GUIDE.md
3. **Learn Code Details:** CODE_WALKTHROUGH.md
4. **See Real Code:** experiments.ipynb (training), prediction.ipynb (inference)
5. **Use Interactively:** app.py (Streamlit web app)

---

## 🎓 Key Takeaways

✅ **What:** Predict customer churn (binary classification)  
✅ **Why:** Early intervention prevents customer loss  
✅ **How:** Neural network trained on historical data  
✅ **Data:** 10,000 customers × 12 features  
✅ **Output:** Probability + classification  
✅ **Threshold:** 0.5 (>0.5 = churn)  
✅ **Deployment:** Streamlit web app available  

---

This is your complete reference! Start with **PROJECT_GUIDE.md** for overview, then dive into **CODE_WALKTHROUGH.md** for details!
