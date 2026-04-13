# Deep Learning for Pediatric Pneumonia Detection from Chest X-rays (Transfer Learning)

## Project Overview
This project uses **transfer learning with PyTorch** to classify pediatric chest X-ray images into:

- **NORMAL**
- **PNEUMONIA**

Instead of training a CNN from scratch, this project uses **pretrained AlexNet and ResNet18** models.  
This approach improves performance and significantly reduces training time.

---

## Why Transfer Learning?
Transfer learning is well suited for this project because:

- pretrained models already learned useful image features
- the dataset is relatively small
- training is faster than building a CNN from scratch
- it improves generalization

---

## Dataset
This project uses the **Pediatric Chest X-ray Pneumonia** dataset.

Expected folder structure:

```text
Pediatric Chest X-ray Pneumonia/
│
├── train/
│   ├── NORMAL/
│   └── PNEUMONIA/
│
└── test/
    ├── NORMAL/
    └── PNEUMONIA/
```

The notebook automatically creates a validation split from the training folder.

---

## Files in the Repository

```text
.
├── README.md
├── requirements.txt
└── pneumonia_transfer_learning_notebook.ipynb
```

---

## Environment Setup

### Clone the repo
```bash
git clone <your-github-repo-link>
cd <your-repo-folder>
```

### Create environment
#### Windows
```bash
python -m venv venv
venv\Scripts\activate
```

#### macOS / Linux
```bash
python3 -m venv venv
source venv/bin/activate
```

### Install dependencies
```bash
pip install -r requirements.txt
```

---

## Required Packages
- torch
- torchvision
- numpy
- pandas
- matplotlib
- scikit-learn
- pillow
- jupyter

---

## How to Run

### Open notebook
```bash
jupyter notebook
```

Then open:

```text
pneumonia_transfer_learning_notebook.ipynb
```

### Update dataset path
Inside the notebook, update:

```python
DATA_DIR = r"C:/Users/defin/Desktop/Deep learning  project/archive (11)/Pediatric Chest X-ray Pneumonia"
```

### Run notebook top to bottom

The notebook includes:
- problem definition
- preprocessing
- EDA
- validation split
- AlexNet transfer learning
- ResNet18 transfer learning
- training curves
- confusion matrix
- ROC curve
- model comparison
- discussion

---

## Project Requirements Checklist
This project satisfies:

- unstructured image data ✅
- deep learning with PyTorch ✅
- documented notebook with markdown explanations ✅
- README with setup instructions ✅
- requirements.txt ✅

---

## Notes
- The first run may take longer because pretrained weights may download.
- Set `FREEZE_FEATURES = True` for faster training.
- Start with 4 epochs for a quick run.

---

## Author
Definate Mudarikwa  
Thompson Rivers University
