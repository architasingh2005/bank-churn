# Bank Churn Project - Visual Guides & Diagrams

## 🗺️ Complete Project Map

```
                         BANK CHURN PREDICTION PROJECT
                         
┌────────────────────────────────────────────────────────────────────────────┐
│                              INPUT PHASE                                   │
│                                                                            │
│  Churn_Modelling[1].csv                                                   │
│  (10,000 customers × 14 features)                                         │
│          │                                                                │
│          └─────────────────────────────┬──────────────────────────────   │
│                                        │                              │
└────────────────────────────────────────┼──────────────────────────────┘
                                         │
┌────────────────────────────────────────▼──────────────────────────────────┐
│                         PREPROCESSING PHASE                               │
│                       (experiments.ipynb)                                 │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 1: Load & Explore                                           │  │
│  │  ├─ Read CSV                                                     │  │
│  │  ├─ View structure                                               │  │
│  │  └─ Check for missing values                                    │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 2: Clean Data                                               │  │
│  │  ├─ Drop: RowNumber, CustomerId, Surname                        │  │
│  │  ├─ Keep: Features + Target (Exited)                            │  │
│  │  └─ Result: 11 columns                                          │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 3: Encode Categorical                                       │  │
│  │  ├─ Gender → LabelEncoder → 0 or 1                              │  │
│  │  └─ Geography → OneHotEncoder → 3 binary columns                │  │
│  │     France  → [1, 0, 0]                                          │  │
│  │     Germany → [0, 1, 0]                                          │  │
│  │     Spain   → [0, 0, 1]                                          │  │
│  │  └─ Save encoders to pickle files                               │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 4: Scale Numerical Features                                 │  │
│  │  ├─ Split: 80% train (8,000), 20% test (2,000)                  │  │
│  │  ├─ StandardScaler: (value - mean) / std_dev                    │  │
│  │  └─ Save scaler to pickle                                       │  │
│  │                                                                   │  │
│  │  Feature ranges after scaling:                                  │  │
│  │  All values approximately between -3 and +3                     │  │
│  │  Mean = 0, Std Dev = 1                                          │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│               Outputs: label_encoder_gender.pkl                          │
│                        onehot_encoder_geo.pkl                            │
│                        scaler.pkl                                        │
└──────────────────────────────────────────────────────────────────────────┘
                                 ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                         TRAINING PHASE                                  │
│                       (experiments.ipynb)                                │
│                                                                          │
│  Training Data: X_train (8,000 × 12), y_train (8,000)                  │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 1: Build Neural Network                                     │  │
│  │                                                                   │  │
│  │                                                                   │  │
│  │     INPUT LAYER                                                  │  │
│  │     (12 neurons)                                                 │  │
│  │     ┌───────────┐                                                │  │
│  │     │ CreditSco │                                                │  │
│  │     │ Geog_F    │                                                │  │
│  │     │ Geog_G    │                                                │  │
│  │     │ Geog_S    │                                                │  │
│  │     │ Gender    │                                                │  │
│  │     │ Age       │                                                │  │
│  │     │ Tenure    │                                                │  │
│  │     │ Balance   │                                                │  │
│  │     │ NumProd   │                                                │  │
│  │     │ CrCard    │                                                │  │
│  │     │ Active    │                                                │  │
│  │     │ Salary    │                                                │  │
│  │     └─────┬─────┘                                                │  │
│  │           │                                                      │  │
│  │           │ 768 connections                                      │  │
│  │           ▼                                                      │  │
│  │     HIDDEN LAYER 1 (64 neurons, ReLU)                           │  │
│  │     ┌──────────────────┐                                         │  │
│  │     │ N1  N2  N3  ...  │                                         │  │
│  │     │ (64 neurons)     │                                         │  │
│  │     │ ReLU activation  │                                         │  │
│  │     └──────┬───────────┘                                         │  │
│  │            │                                                     │  │
│  │            │ 2,048 connections                                   │  │
│  │            ▼                                                     │  │
│  │     HIDDEN LAYER 2 (32 neurons, ReLU)                           │  │
│  │     ┌──────────────────┐                                         │  │
│  │     │ N1  N2  N3  ...  │                                         │  │
│  │     │ (32 neurons)     │                                         │  │
│  │     │ ReLU activation  │                                         │  │
│  │     └──────┬───────────┘                                         │  │
│  │            │                                                     │  │
│  │            │ 32 connections                                      │  │
│  │            ▼                                                     │  │
│  │     OUTPUT LAYER (1 neuron)                                      │  │
│  │     ┌────────────────────┐                                       │  │
│  │     │ Probability (0-1)  │                                       │  │
│  │     │ Sigmoid activation │                                       │  │
│  │     └────────────────────┘                                       │  │
│  │                                                                   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 2: Compile Model                                            │  │
│  │  ├─ Optimizer: Adam (learning_rate=0.01)                         │  │
│  │  ├─ Loss: BinaryCrossentropy                                    │  │
│  │  └─ Metrics: Accuracy                                            │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 3: Setup Callbacks                                          │  │
│  │  ├─ EarlyStopping: Stop if no improvement for 5 epochs           │  │
│  │  └─ TensorBoard: Log training metrics                            │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 4: Train Model (100 epochs max)                             │  │
│  │                                                                   │  │
│  │  Epoch 1:  Loss=0.70, Accuracy=60%, Val_Loss=0.68               │  │
│  │  Epoch 5:  Loss=0.50, Accuracy=75%, Val_Loss=0.52               │  │
│  │  Epoch 10: Loss=0.40, Accuracy=82%, Val_Loss=0.42               │  │
│  │  Epoch 20: Loss=0.30, Accuracy=88%, Val_Loss=0.35               │  │
│  │  Epoch 30: Loss=0.27, Accuracy=90%, Val_Loss=0.31               │  │
│  │  Epoch 40: Loss=0.26, Accuracy=91%, Val_Loss=0.30               │  │
│  │  Epoch 45: Loss=0.25, Accuracy=91%, Val_Loss=0.28  ✓ Best       │  │
│  │  Epoch 46: Loss=0.25, Accuracy=91%, Val_Loss=0.29  ✗ Stopped    │  │
│  │  (No improvement for 5 epochs → Early Stopping triggered)        │  │
│  │                                                                   │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                             ↓                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ Step 5: Save Model                                               │  │
│  │  └─ model.h5 (includes weights, architecture, config)           │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                          │
│               Output: model.h5 (Trained Neural Network)                 │
└──────────────────────────────────────────────────────────────────────────┘
                                 ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                      PREDICTION/INFERENCE PHASE                          │
│                 (prediction.ipynb or app.py)                            │
│                                                                          │
│  Load Phase:                                                             │
│  ├─ model.h5                                                             │
│  ├─ label_encoder_gender.pkl                                            │
│  ├─ onehot_encoder_geo.pkl                                              │
│  └─ scaler.pkl                                                           │
│                             ↓                                            │
│  New Customer Input:                                                     │
│  ├─ CreditScore: 600                                                     │
│  ├─ Geography: "France"                                                  │
│  ├─ Gender: "Male"                                                       │
│  ├─ Age: 40                                                              │
│  ├─ Tenure: 3                                                            │
│  ├─ Balance: 60,000                                                      │
│  ├─ NumOfProducts: 2                                                     │
│  ├─ HasCrCard: 1                                                         │
│  ├─ IsActiveMember: 1                                                    │
│  └─ EstimatedSalary: 50,000                                              │
│                             ↓                                            │
│  Encoding (using saved encoders):                                        │
│  ├─ Gender: "Male" → 1                                                   │
│  ├─ Geography: "France" → [1, 0, 0]                                      │
│  └─ Result: 1 row × 12 columns                                           │
│                             ↓                                            │
│  Scaling (using saved scaler):                                           │
│  ├─ Apply training mean/std                                              │
│  └─ Result: Normalized values on same scale as training                  │
│                             ↓                                            │
│  Prediction:                                                             │
│  ├─ Feed through model                                                   │
│  ├─ Output: 0.72 (probability)                                           │
│  └─ Interpretation: 72% likely to churn                                  │
│                             ↓                                            │
│  Threshold Decision:                                                     │
│  ├─ If probability > 0.5 → "WILL CHURN" (Red, urgent!)                 │
│  ├─ If probability ≤ 0.5 → "WILL STAY" (Green, safe)                   │
│  └─ Result: "The customer is likely to churn."                           │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
                                 ↓
┌──────────────────────────────────────────────────────────────────────────┐
│                           OUTPUT PHASE                                   │
│                                                                          │
│  User sees:                                                              │
│  "Churn Probability: 0.72"                                              │
│  ❌ "The customer is likely to churn."                                   │
│                                                                          │
│  OR                                                                      │
│                                                                          │
│  ✅ "The customer is not likely to churn."                               │
│                                                                          │
│  Business Action:                                                        │
│  ├─ If churning: Offer retention deal                                   │
│  ├─ If staying: Continue normal service                                 │
│  └─ Reduce customer loss, increase loyalty                              │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 🔀 Data Transformation Pipeline

```
BEFORE (Raw CSV):
┌─────────────┬──────────┬─────────┬────────┬──────────────┬─────────┐
│ RowNumber   │CustomerId│ Surname │ Gender │ Geography    │ Exited  │
├─────────────┼──────────┼─────────┼────────┼──────────────┼─────────┤
│      1      │   1625    │  Smith  │ Male   │   France     │    1    │
│      2      │   1628    │  Johnson│ Female │   Germany    │    0    │
│      3      │   1629    │  Brown  │ Male   │   Spain      │    1    │
└─────────────┴──────────┴─────────┴────────┴──────────────┴─────────┘
    ↓ (Drop useless columns)
    
STEP 1 RESULT:
┌────────┬───────────┬─────────┬──────────────┬─────────┐
│ Gender │ Geography │CreditSco│ Balance      │ Exited  │
├────────┼───────────┼─────────┼──────────────┼─────────┤
│ Male   │  France   │   600   │  60,000      │    1    │
│ Female │  Germany  │   700   │  80,000      │    0    │
│ Male   │  Spain    │   750   │  50,000      │    1    │
└────────┴───────────┴─────────┴──────────────┴─────────┘
    ↓ (Encode categorical)
    
STEP 2 RESULT:
┌────────┬──────────────┬──────────────┬──────────────┬──────────┬─────────┐
│GenderEx│ Geog_France  │ Geog_Germany │ Geog_Spain   │CreditSco │ Exited  │
├────────┼──────────────┼──────────────┼──────────────┼──────────┼─────────┤
│   1    │      1       │      0       │      0       │   600    │    1    │
│   0    │      0       │      1       │      0       │   700    │    0    │
│   1    │      0       │      0       │      1       │   750    │    1    │
└────────┴──────────────┴──────────────┴──────────────┴──────────┴─────────┘
    ↓ (Scale numerical)
    
FINAL RESULT (Ready for model):
┌────────┬──────────────┬──────────────┬──────────────┬───────────┬─────────┐
│GenderEx│ Geog_France  │ Geog_Germany │ Geog_Spain   │CreditScore│ Target  │
├────────┼──────────────┼──────────────┼──────────────┼───────────┼─────────┤
│ 1.00   │    1.00      │    0.00      │    0.00      │  -0.45    │    1    │
│-1.00   │    0.00      │    1.00      │    0.00      │   0.52    │    0    │
│ 1.00   │    0.00      │    0.00      │    1.00      │   0.89    │    1    │
└────────┴──────────────┴──────────────┴──────────────┴───────────┴─────────┘
   (All values normalized to same scale, ready for neural network)
```

---

## 🎛️ Model Training Process

```
EPOCH 1:
Random weights initialized
Data sent through network
Forward pass → Prediction (mostly wrong)
Loss calculated: 0.70
Backward pass → Gradients computed
Weights updated by Adam optimizer

EPOCH 2-10:
Repeat with updated weights
Loss decreases: 0.70 → 0.50 → 0.40
Model learning: Accuracy increases 50% → 82%

EPOCH 20-40:
Loss: 0.40 → 0.30 → 0.27
Accuracy: 82% → 88% → 90%
Validation loss follows similar trend (good sign - not overfitting)

EPOCH 45: [BEST]
Loss: 0.25
Accuracy: 91%
Val_Loss: 0.28
✓ Save these weights

EPOCH 46: [STOP]
Loss: 0.25
Accuracy: 91%
Val_Loss: 0.29
✗ No improvement for 5 epochs
✗ EarlyStopping triggered
✗ Stop training, use weights from Epoch 45

WHY EarlyStopping?
- Prevents overfitting (memorizing training data)
- Saves time and compute resources
- Keeps best performing model
```

---

## 📊 Feature Importance (Conceptual)

```
Which features most influence churn decision?

┌─────────────────────────────────────┐
│ Influential Patterns Found:         │
├─────────────────────────────────────┤
│ Age: Older customers churn more     │
│ └─ Strong signal ████████░░         │
│                                     │
│ Tenure: Longer tenure = less churn  │
│ └─ Strong signal ████████░░         │
│                                     │
│ Balance: Low balance = higher churn │
│ └─ Moderate signal ██████░░░░       │
│                                     │
│ NumOfProducts: Fewer = higher churn │
│ └─ Moderate signal ██████░░░░       │
│                                     │
│ Geography: Germany higher churn     │
│ └─ Weak signal ████░░░░░░           │
│                                     │
│ CreditScore: Moderate correlation   │
│ └─ Weak signal ████░░░░░░           │
│                                     │
│ IsActiveMember: Inactive = churn    │
│ └─ Strong signal ████████░░         │
│                                     │
│ Other: Minimal influence            │
│ └─ Weak signal ██░░░░░░░░           │
│                                     │
└─────────────────────────────────────┘

Note: Model learns these patterns automatically!
```

---

## 🔄 Encoding Reference

```
LABEL ENCODING (Gender)
Before (Text):          After (Number):
Male      ─────────→    1
Female    ─────────→    0

Use: Binary categories only

ADVANTAGES:           DISADVANTAGES:
✓ Simple              ✗ Can imply ordering (1 > 0)
✓ Fast                ✗ Not suitable for >2 categories
✓ Low memory


ONE-HOT ENCODING (Geography)
Before (Text):          After (Binary Columns):
France    ─────────→    [1, 0, 0]
Germany   ─────────→    [0, 1, 0]
Spain     ─────────→    [0, 0, 1]

Use: Multi-category nominal data

ADVANTAGES:                DISADVANTAGES:
✓ No false ordering        ✗ More columns created
✓ Works for any categories ✗ Uses more memory
✓ Standard in ML


STANDARD SCALING
Before (Original):      After (Scaled):
CreditScore: 450            -2.13
CreditScore: 500            -1.55
CreditScore: 600            -0.22
CreditScore: 700             1.10
CreditScore: 750             1.67

Formula: (value - mean) / std_dev
Mean of scaled: 0
Std Dev of scaled: 1

ADVANTAGES:
✓ Neural nets train faster
✓ Weights initialize better
✓ Learning more stable
✓ Fair comparison between features
```

---

## 🎯 Prediction Probability Scale

```
0.0          0.25          0.5          0.75         1.0
│             │             │             │            │
│ Will Stay   │  Probably   │   Edge     │  Probably  │ Will
│ (100%)      │  Stay       │   Case     │  Churn     │ Churn
│             │             │             │            │ (100%)
│             │  (75%)      │   (50%)    │ (75%)      │
│             │             │             │            │
├─────────────┼─────────────┼─────────────┼────────────┤
│                                                      │
└──────────── THRESHOLD = 0.5 ────────────────────────┘

Examples:
0.15 → "Will NOT churn"       (15% risk - safe)
0.35 → "Will NOT churn"       (35% risk - safe)
0.50 → "Will NOT churn"       (50% risk - borderline, considered safe)
0.65 → "WILL churn"           (65% risk - action needed!)
0.85 → "WILL churn"           (85% risk - very likely to churn!)
```

---

## 📈 Loss & Accuracy Curves During Training

```
IDEAL Training Pattern:

Loss (Lower is better)          Accuracy (Higher is better)
│                               │
│ ╲╲                            │ ╱╱
│  ╲╲ Training Loss             │╱╱ Training Accuracy
│   ╲                           │  (keeps improving)
│    ╲╲___                      │  ╱╱╱╱
│        ╲╲___ Validation Loss  │ ╱
│            ╲              ╱╱╱ │╱ Validation Accuracy
│             ╲           ╱    │ (plateaus = good)
│              ╲──────────      │
│                               │
└─────────────────────────→      └──────────────────────→
  Epochs                          Epochs

GOOD SIGNS:
✓ Both loss & accuracy improving
✓ Validation loss follows training loss closely
✓ Early stopping prevents divergence

BAD SIGNS:
✗ Training loss down, validation loss up (overfitting!)
✗ No improvement after many epochs (stuck)
✗ Loss increasing (learning rate too high)
```

---

## 💾 File Dependency Graph

```
                    Churn_Modelling[1].csv
                           │
                           ▼
                    experiments.ipynb
                    (Training Script)
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
      model.h5    label_encoder_     onehot_encoder_
                  gender.pkl         geo.pkl
                          │                │
                          └────────┬───────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │                             │
        prediction.ipynb                      app.py
        (Jupyter notebook)              (Streamlit Web App)
        (Manual prediction)             (Interactive UI)
                    │                             │
                    └──────────────┬──────────────┘
                                   │
                                   ▼
                            Output: Prediction
                         "Will Churn" or "Will Stay"
```

---

## 🚀 Deployment Flow

```
Local Development:
experiments.ipynb ──> Outputs: model.h5 + encoders + scaler
                              (saved in project folder)

Version Control:
Git repository ──> Commit code + saved models
                  └─ .gitignore (exclude large files if needed)

Deployment (Render/Heroku):
Repository pushed ──> Render detects render.yaml
                         ├─ Install dependencies (requirements.txt)
                         ├─ Run app.py (Streamlit)
                         └─ Expose at public URL

                    Users access: https://bank-churn.onrender.com
                         ├─ Enter customer data
                         ├─ Click predict
                         └─ Get result: "Will Churn" or "Will Stay"
```

---

## 🔑 Key Concepts Summary

| Concept | What | Why | How |
|---------|------|-----|-----|
| **Binary Classification** | 2 outcomes (Yes/No) | Churn problem is Yes/No | Use sigmoid output (0-1) |
| **Training Data** | 80% of samples | Learn patterns | Use for weight updates |
| **Test Data** | 20% of samples | Evaluate honestly | Check on unseen data |
| **Overfitting** | Memorizing training | Bad generalization | Use EarlyStopping |
| **Standardization** | Scale to mean=0, std=1 | Faster learning | (x-mean)/std |
| **Forward Pass** | Predict on data | Get output | Input → Network → Output |
| **Backward Pass** | Calculate gradients | Optimize weights | Output → Gradients → Input |
| **Learning Rate** | Step size for updates | Control learning speed | 0.01 = balanced |
| **Epoch** | One pass through all data | Train iteratively | 100 max epochs |
| **Threshold** | Decision boundary | Classify probability | 0.5 = default |

---

This visual guide helps understand the STRUCTURE, FLOW, and TRANSFORMATIONS happening at each stage!
