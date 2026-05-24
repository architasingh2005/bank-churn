# Bank Churn Project - Detailed Code Walkthrough

## 🎯 Quick Navigation
- [experiments.ipynb](#experimentsoipynb-training-pipeline)
- [prediction.ipynb](#predictionipynb-inference-example)
- [app.py](#apppy-web-interface)

---

## experiments.ipynb (Training Pipeline)

### 📦 Cell 1: Import Libraries
```python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler, LabelEncoder
import pickle
```

**What:**
- `pandas`: Work with data tables (like Excel in Python)
- `train_test_split`: Split data into training and testing sets
- `StandardScaler`: Normalize numerical values
- `LabelEncoder`: Convert text labels to numbers
- `pickle`: Save Python objects to files

**Why:**
These tools handle the entire data preparation pipeline

**How:**
```
pandas → read CSV files, manipulate data
sklearn → preprocessing tools for ML
pickle → persist objects between sessions
```

---

### 📂 Cell 2: Load Dataset
```python
data = pd.read_csv("Churn_Modelling[1].csv")
data.head()  # Display first 5 rows
```

**What:** Read the CSV file into a DataFrame (table format)

**Why:** Need to examine data before processing

**How:**
```
File: Churn_Modelling[1].csv
    ↓
    Read all rows and columns
    ↓
    Create DataFrame (10,000 rows × 14 columns)
    ↓
    Display first 5 rows to verify
```

---

### 🧹 Cell 3: Drop Irrelevant Columns
```python
data = data.drop(['RowNumber', 'CustomerId', 'Surname'], axis=1)
```

**What:** Remove 3 columns that don't help predict churn

**Why:**
- RowNumber: Just an index (no predictive value)
- CustomerId: Unique ID (no pattern)
- Surname: Name doesn't predict behavior

**How:**
```
Original columns: 14
    ↓ Remove 3 non-predictive columns
Result columns: 11
```

**Result:** 
- CreditScore, Geography, Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary, Exited

---

### 🔤 Cell 4: Encode Gender (Label Encoding)
```python
label_encoder_gender = LabelEncoder()
data['Gender'] = label_encoder_gender.fit_transform(data['Gender'])
```

**What:** Convert Gender text values to numbers

**Why:** Neural networks need numerical inputs, not text

**How:**
```
Original:          Encoded:
Male      →        1
Female    →        0
Male      →        1
Female    →        0
...                ...
```

**Step-by-step:**
1. `LabelEncoder()`: Create encoder object
2. `.fit_transform()`: Learn unique values AND convert in one step
   - Learn: Male, Female
   - Transform: All rows → 1, 0
3. Assign back to `data['Gender']`

**Result:** Gender column now contains 0s and 1s

---

### 🗺️ Cell 5-7: Encode Geography (One-Hot Encoding)
```python
from sklearn.preprocessing import OneHotEncoder

onehot_encoder_geo = OneHotEncoder()
geo_encoder = onehot_encoder_geo.fit_transform(data[['Geography']])

geo_encoder.toarray()  # View as array
onehot_encoder_geo.get_feature_names_out(['Geography'])  # Get column names
```

**What:** Convert Geography categories to binary columns

**Why:** Geography has 3 values (France, Germany, Spain) - can't use simple encoding like Gender

**How:**
```
Original Geography:
France    →  [1, 0, 0]  (France column = 1, others = 0)
Germany   →  [0, 1, 0]  (Germany column = 1, others = 0)
Spain     →  [0, 0, 1]  (Spain column = 1, others = 0)
France    →  [1, 0, 0]
...              ...

Why not just: France=0, Germany=1, Spain=2?
Because model would think Spain(2) > Germany(1) > France(0)
This creates false ranking relationship!
```

**Result:** 3 new binary columns (Geography_France, Geography_Germany, Geography_Spain)

---

### 💾 Cell 8: Save Encoders
```python
with open('label_encoder_gender.pkl', 'wb') as file:
    pickle.dump(label_encoder_gender, file)
    
with open('onehot_encoder_geo.pkl', 'wb') as file:
    pickle.dump(onehot_encoder_geo, file)
```

**What:** Save encoder objects to files

**Why:** Must use EXACT same encoders for predictions
- If we train with (Male=1, Female=0)
- We must predict with (Male=1, Female=0)
- Otherwise predictions are wrong!

**How:**
```
Step 1: Open file in write-binary mode ('wb')
Step 2: pickle.dump() → Convert Python object to bytes
Step 3: Write bytes to file
Step 4: File automatically closes

Later in prediction.py:
Step 1: Open file in read-binary mode ('rb')
Step 2: pickle.load() → Convert bytes back to Python object
Step 3: Use encoder as if freshly created
```

---

### 🎯 Cell 9: Combine One-Hot Encoded Geography
```python
geo_encoded_df = pd.DataFrame(
    geo_encoder.toarray(),
    columns=onehot_encoder_geo.get_feature_names_out(['Geography'])
)

data = pd.concat([data.drop('Geography', axis=1), geo_encoded_df], axis=1)
```

**What:** Add Geography columns to dataset and remove original Geography

**Why:** Need numeric columns, not text

**How:**
```
Before:
Geography | CreditScore | Gender | Age | ...
France    | 600         | 1      | 40  | ...
Germany   | 700         | 0      | 35  | ...

After:
Geography_France | Geography_Germany | Geography_Spain | CreditScore | Gender | Age | ...
1                | 0                 | 0               | 600         | 1      | 40  | ...
0                | 1                 | 0               | 700         | 0      | 35  | ...
```

---

### 📊 Cell 10: Split Data & Scale Features
```python
X = data.drop('Exited', axis=1)  # Features (independent variables)
y = data['Exited']                # Target (dependent variable)

X_train, X_test, y_train, y_test = train_test_split(
    X, y, 
    test_size=0.2,          # 20% for testing
    random_state=42         # Reproducible split
)

scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)  # Fit AND transform training data
X_test = scaler.transform(X_test)        # Only transform test data
```

**What:** 
1. Separate features (X) from target (y)
2. Split into 80% train, 20% test
3. Normalize all values

**Why:**
- Train on 80%, test on unseen 20% for honest evaluation
- Normalization: Neural networks train faster on normalized data
- `fit_transform` on train: Learn mean/std from training data
- `transform` on test: Apply same scaling (don't fit again!)

**How:**
```
Original value: 50,000 (salary)
Training mean: 100,000
Training std: 30,000

Normalized = (50,000 - 100,000) / 30,000 = -1.67

All values now between roughly -3 to +3 (standard normal distribution)
```

**Result:**
```
X_train: 8,000 rows × 12 columns (normalized)
X_test: 2,000 rows × 12 columns (normalized)
y_train: 8,000 churn labels
y_test: 2,000 churn labels
```

---

### 💾 Cell 11: Save Scaler
```python
with open('scaler.pkl', 'wb') as file:
    pickle.dump(scaler, file)
```

**What:** Save the scaler object

**Why:** When making new predictions, must scale same way as training
- Use TRAINING mean/std, not new data mean/std
- Otherwise new data not on same scale as training data
- Model makes wrong predictions

---

### 🧠 Cell 12: Build Neural Network
```python
from tensorflow.keras.models import Sequential
from tensorflow.keras.layers import Dense

model = Sequential([
    Dense(64, activation='relu', input_shape=(X_train.shape[1],)),  # Input + Hidden1
    Dense(32, activation='relu'),                                    # Hidden2
    Dense(1, activation='sigmoid')                                   # Output
])
```

**What:** Create a 3-layer neural network

**Architecture:**
```
Input Layer (12 neurons):
    CreditScore, Geography_France, Geography_Germany, Geography_Spain,
    Gender, Age, Tenure, Balance, NumOfProducts, HasCrCard, IsActiveMember, EstimatedSalary

    ↓ Dense(64, relu)

Hidden Layer 1 (64 neurons):
    64 neurons with ReLU activation
    Each neuron: weighted sum of all 12 inputs
    ReLU: If value > 0, keep it; else make 0

    ↓ Dense(32, relu)

Hidden Layer 2 (32 neurons):
    32 neurons with ReLU activation
    Each neuron: weighted sum of all 64 inputs from layer 1

    ↓ Dense(1, sigmoid)

Output Layer (1 neuron):
    1 neuron with Sigmoid activation
    Output: Probability between 0 and 1 (0% to 100% churn risk)
```

**Why:**
- **ReLU activation:** Introduces non-linearity (captures complex patterns)
- **Sigmoid activation:** Outputs probability (0-1 range perfect for classification)
- **Pyramid shape (12→64→32→1):** Compresses information gradually

---

### ⚙️ Cell 13: Compile Model
```python
import tensorflow
opt = tensorflow.keras.optimizers.Adam(learning_rate=0.01)
model.compile(
    optimizer=opt,
    loss='binary_crossentropy',
    metrics=['accuracy']
)
```

**What:** Configure model for training

**Why:** Tell model HOW to learn

**How:**
```
Optimizer (Adam):
    - Learning rate 0.01: Size of weight updates
    - Too high: Jumps over good solutions
    - Too low: Learning very slow
    
Loss Function (Binary Crossentropy):
    - Measures how wrong predictions are
    - Lower loss = better predictions
    - Formula optimized for binary classification

Metrics (Accuracy):
    - How many predictions are correct
    - Not directly used for training, just to monitor
```

---

### 📈 Cell 14: Setup Training Callbacks
```python
log_dir = "logs/fit" + datetime.datetime.now().strftime("%Y%m%d - %H%M%S")
tensorflow_callback = TensorBoard(log_dir=log_dir, histogram_freq=1)

early_stopping_callback = EarlyStopping(
    monitor='val_loss',     # Watch validation loss
    patience=5,             # Wait 5 epochs without improvement
    restore_best_weights=True  # Load best weights when done
)
```

**What:** Setup callbacks (functions that run during training)

**Why:**
- **TensorBoard:** Visualize training progress in graphs
- **EarlyStopping:** Stop if model stops improving (prevent overfitting)

**How:**
```
Epoch 1: val_loss = 0.50 ✓ (best so far)
Epoch 2: val_loss = 0.48 ✓ (best so far)
Epoch 3: val_loss = 0.47 ✓ (best so far)
Epoch 4: val_loss = 0.48 ✗ (worse)
Epoch 5: val_loss = 0.49 ✗ (worse)
Epoch 6: val_loss = 0.50 ✗ (worse)
Epoch 7: val_loss = 0.51 ✗ (worse) - Stop! Restore weights from Epoch 3
```

---

### 🏋️ Cell 15: Train Model
```python
history = model.fit(
    X_train, y_train,
    validation_data=(X_test, y_test),
    epochs=100,
    callbacks=[tensorflow_callback, early_stopping_callback]
)
```

**What:** Train the neural network

**Why:** Use backpropagation to adjust weights and minimize loss

**How:**
```
For each epoch (iteration through all data):
    1. Forward pass: Predict on training data
    2. Calculate loss: How far from actual labels
    3. Backward pass: Calculate gradients (how to fix weights)
    4. Update weights: Using optimizer (Adam)
    5. Validate: Check loss on test data
    6. Check callbacks: Should we continue? (EarlyStopping)
```

**Process visual:**
```
Initial random weights:
    Loss = 0.8 (very wrong)
    Accuracy = 50% (random guessing)

After training:
    Loss = 0.3 (much better)
    Accuracy = 85% (learning!)

Stops early if no improvement for 5 epochs
```

---

### 💾 Cell 16: Save Model
```python
model.save('model.h5')
```

**What:** Save trained model to file

**Why:** Don't retrain every time - takes hours!

**How:**
```
model.h5 contains:
├── Architecture (layers, neurons, activations)
├── Weights (optimized values from training)
├── Biases (fine-tuning values)
└── Configuration (optimizer, loss, metrics)
```

---

## prediction.ipynb (Inference Example)

### 📥 Cell 1-2: Load Model & Artifacts
```python
from tensorflow.keras.models import load_model
import pickle

model = load_model('model.h5')

with open('onehot_encoder_geo.pkl', 'rb') as file:
    label_encoder_geo = pickle.load(file)

with open('label_encoder_gender.pkl', 'rb') as file:
    label_encoder_gender = pickle.load(file)

with open('scaler.pkl', 'rb') as file:
    scaler = pickle.load(file)
```

**What:** Load all saved objects from training

**Why:** Reuse trained model without retraining

**How:**
```
model.h5 (trained ANN) ──┐
onehot_encoder_geo.pkl ──┼──> Load into memory
label_encoder_gender.pkl─┤
scaler.pkl ──────────────┘

Now ready to make predictions!
```

---

### 👤 Cell 3: Create Customer Input
```python
input_data = {
    'CreditScore': 600,
    'Geography': 'France',
    'Gender': 'Male',
    'Age': 40,
    'Tenure': 3,
    'Balance': 60000,
    'NumOfProducts': 2,
    'HasCrCard': 1,
    'IsActiveMember': 1,
    'EstimatedSalary': 50000
}
```

**What:** Example customer data to predict

**Why:** Same format as training data

**How:**
```
Each key-value pair:
    Key: Feature name (must match training)
    Value: Customer value
```

---

### 🗺️ Cell 4-6: Encode Categorical Features
```python
# Geography
geo_encoded = label_encoder_geo.transform([[input_data['Geography']]]).toarray()
geo_encoded_df = pd.DataFrame(
    geo_encoded,
    columns=label_encoder_geo.get_feature_names_out(['Geography'])
)

# Gender
input_df = pd.DataFrame([input_data])
input_df['Gender'] = label_encoder_gender.transform(input_df['Gender'])
```

**What:** Convert text to numbers using TRAINED encoders

**Why:** Model trained on numbers, not text

**How:**
```
'France' ──> [1, 0, 0] (Geography_France, Germany, Spain)
'Male' ────> 1

Now all values are numerical
```

---

### 🔗 Cell 7: Combine Features
```python
input_df = pd.concat([
    input_df.drop('Geography', axis=1),
    geo_encoded_df
], axis=1)
```

**What:** Create final feature matrix

**Why:** Remove Geography text, add one-hot columns

**Result:**
```
CreditScore | Gender | Age | ... | Geography_France | Geography_Germany | Geography_Spain
600         | 1      | 40  | ... | 1                | 0                 | 0
```

---

### 📏 Cell 8: Scale Data
```python
input_scaled = scaler.transform(input_df)
```

**What:** Normalize using TRAINED scaler

**Why:** Scale must match training data

**How:**
```
For each feature:
    scaled_value = (raw_value - training_mean) / training_std
```

---

### 🎯 Cell 9-10: Make Prediction
```python
prediction = model.predict(input_scaled)
prediction_probs = prediction[0][0]

if prediction_probs > 0.5:
    print('The customer is likely to churn.')
else:
    print('The customer is not likely to churn')
```

**What:** Get model output and interpret

**Why:** Output is probability, need threshold

**How:**
```
input_scaled (1×12) ──> model ──> prediction_probs (0-1)

Interpretation:
    0.0 = 0% churn risk (definitely stay)
    0.5 = 50% churn risk (decision boundary)
    1.0 = 100% churn risk (definitely churn)

Threshold: 0.5
    > 0.5 → Predict churn
    ≤ 0.5 → Predict no churn
```

---

## app.py (Web Interface)

### 📥 Cell 1-5: Load Model & Setup
```python
import streamlit as st
import tensorflow as tf
from sklearn.preprocessing import StandardScaler, LabelEncoder, OneHotEncoder
import pickle
import pandas as pd
import numpy as np

model = tf.keras.models.load_model('model.h5')

with open('onehot_encoder_geo.pkl', 'rb') as file:
    onehot_encoder_geo = pickle.load(file)

with open('label_encoder_gender.pkl', 'rb') as file:
    label_encoder_gender = pickle.load(file)

with open('scaler.pkl', 'rb') as file:
    scaler = pickle.load(file)
```

**What:** Load all trained objects

**Why:** Initialize app with saved models

---

### 🎨 Cell 6-16: Create User Interface
```python
st.title('Customer Churn Prediction')

geography = st.selectbox('Geography', onehot_encoder_geo.categories_[0])
gender = st.selectbox('Gender', label_encoder_gender.classes_)
age = st.slider('Age', 18, 92)
balance = st.number_input('Balance')
credit_score = st.number_input('Credit Score')
estimated_salary = st.number_input('Estimated Salary')
tenure = st.slider('Tenure', 0, 10)
num_of_products = st.slider('Number of Products', 1, 4)
has_cr_card = st.selectbox('Has Credit Card', [0, 1])
is_active_member = st.selectbox('Is Active Member', [0, 1])
```

**What:** Create interactive input widgets

**Why:** Allow non-technical users to enter data

**How:**
```
selectbox: Dropdown menu with predefined options
slider: Range selector (drag to choose)
number_input: Text box for numbers

User fills form ──> Click ──> Goes to prediction code below
```

---

### 🔄 Cell 17-26: Prepare & Predict
```python
input_data = pd.DataFrame({
    'CreditScore': [credit_score],
    'Gender': [label_encoder_gender.transform([gender])[0]],
    'Age': [age],
    'Tenure': [tenure],
    'Balance': [balance],
    'NumOfProducts': [num_of_products],
    'HasCrCard': [has_cr_card],
    'IsActiveMember': [is_active_member],
    'EstimatedSalary': [estimated_salary]
})

geo_encoded = onehot_encoder_geo.transform([[geography]]).toarray()
geo_encoded_df = pd.DataFrame(
    geo_encoded,
    columns=onehot_encoder_geo.get_feature_names_out(['Geography'])
)

input_data = pd.concat(
    [input_data.reset_index(drop=True), geo_encoded_df],
    axis=1
)

input_data_scaled = scaler.transform(input_data)
prediction = model.predict(input_data_scaled)
prediction_proba = prediction[0][0]
```

**What:** Same process as prediction.ipynb (encode → scale → predict)

**Why:** Streamlit app uses same pipeline

**How:**
```
User inputs ──> Encode categorical ──> Scale ──> Predict ──> Display
```

---

### 📊 Cell 27: Display Results
```python
st.write(f'Churn Probability: {prediction_proba:.2f}')

if prediction_proba > 0.5:
    st.error('The customer is likely to churn.')
else:
    st.success('The customer is not likely to churn.')
```

**What:** Show results with color coding

**Why:** Visual feedback for users

**How:**
```
Probability displayed with 2 decimal places

If > 0.5: Red box (error state) = BAD (will churn)
If ≤ 0.5: Green box (success state) = GOOD (will stay)
```

---

## 🔑 Key Files Relationship

```
Training Phase:
Churn_Modelling[1].csv ──> experiments.ipynb ──> model.h5 + encoders + scaler

Prediction Phase:
New Customer Data ──> prediction.ipynb ──> Prediction
                  ──> app.py (Streamlit) ──> Web UI ──> Prediction
```

---

## 📋 Complete Process Flow

```
1. TRAINING
   Load Data (CSV)
      ↓
   Remove noise (drop columns)
      ↓
   Encode categorical (Gender, Geography)
      ↓
   Normalize numerical values
      ↓
   Split 80/20
      ↓
   Build Neural Network
      ↓
   Train (backpropagation)
      ↓
   Save: model.h5, encoders, scaler

2. PREDICTION
   Load: model.h5, encoders, scaler
      ↓
   Input customer data
      ↓
   Encode (same as training)
      ↓
   Normalize (same as training)
      ↓
   Feed to model
      ↓
   Get probability (0-1)
      ↓
   Compare to 0.5 threshold
      ↓
   Display: "Will Churn" or "Will Stay"
```

---

## 🎓 Learning Progression

1. **Beginner:** Understand problem statement
2. **Intermediate:** Follow data flow through each notebook
3. **Advanced:** Understand why each preprocessing step matters
4. **Expert:** Modify parameters, experiment with architecture, evaluate metrics

---

This guide explains WHAT each line does, WHY it's done, and HOW it works!
