# AST-GNN Code Similarity Project

## 🚀 How to Run

### Step 1: Setup Google Colab
1. Go to [Google Colab](https://colab.research.google.com/)
2. Upload the `.ipynb` file to your Google Drive
3. Open the notebook in Colab

### Step 2: Enable GPU
```python
# In Colab: Runtime → Change runtime type → GPU → T4
# This makes training 10x faster!
```

### Step 3: Run All Cells
- Click **"Runtime"** → **"Run all"**
- OR Press **Ctrl+F9**
- The notebook will automatically install dependencies and run everything

## ⚡ What Happens Automatically

1. **Installs required packages** (torch, torch-geometric, etc.)
2. **Creates training data** with code pairs
3. **Shows AST visualizations** - tree structures of code
4. **Trains the AI model** (takes 2-5 minutes with T4 GPU)
5. **Tests the model** and shows results
6. **Gives you ready-to-use functions** for comparing codes

## 🎯 Key Project Features

### 🔍 **Smart Code Comparison**
- Not just text matching - understands what code **actually does**
- Example: `add(a,b)` and `sum(x,y)` are recognized as same

### 🌳 **AST Technology**
- Converts code to **tree structures** (Abstract Syntax Trees)
- Analyzes **code structure** not just text
- Shows visual diagrams of code anatomy

### 🧠 **AI Model (GNN)**
- Uses **Graph Neural Networks** on code trees
- **Anti-collapse training** - prevents AI from taking shortcuts
- Learns **semantic meaning** of code

### 📊 **Visualization**
- **Side-by-side AST comparisons**
- **Training progress graphs**
- **Similarity scores** between codes

## 💡 After Training - Use These Functions

```python
# Check if two codes do the same thing
similarity, is_equivalent = check_equivalence(code1, code2)

# Get AI embedding for any code
embedding = generate_embedding(your_code)
```

## 🎪 Cool Demo Results
- **Similar codes**: High similarity score (0.7-0.9)
- **Different codes**: Low similarity score (0.1-0.4)
- **Works on**: Math functions, string operations, algorithms

## ⏱️ Expected Runtime
- **With T4 GPU**: 2-5 minutes total
- **Without GPU**: 10-15 minutes total

## 🛠️ Technical Stack
- **PyTorch + PyTorch Geometric** - AI framework
- **NetworkX** - Graph visualization
- **AST** - Python code parsing
- **Matplotlib** - Charts and diagrams

**Just run the notebook - everything works automatically!** 🎉