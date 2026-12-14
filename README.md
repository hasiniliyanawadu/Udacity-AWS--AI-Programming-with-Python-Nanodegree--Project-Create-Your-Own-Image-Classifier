# Udacity-AWS--AI-Programming-with-Python-Nanodegree--Project-Create-Your-Own-Image-Classifier
PyTorch flower image classifier built for the Udacity / AWS AI &amp; ML Scholarship AI Programming with Python Nanodegree, including Jupyter notebook exploration, data/model utilities, and category mappings.

# Create Your Own Image Classifier

A project submission for the **AWS AI & ML Scholarship Program — AI Programming with Python Nanodegree**, focused on building and running a deep learning image classifier using PyTorch and category label mappings (`cat_to_name.json`).

## Project Structure

Based on the contents of `Has362-AI-Programming-with-Python-Final-Project-Own-Image-Classifier--26760f8/`:

```text
Has362-AI-Programming-with-Python-Final-Project-Own-Image-Classifier--26760f8/
├── .gitignore
├── CODEOWNERS
├── LICENSE
├── README.md
├── Image Classifier Project.ipynb
├── cat_to_name.json
├── data_utils_py.py
├── model_utils_py.py
├── manual.yml
├── predict.py
├── train.py
└── assets/
    ├── Flowers.png
    └── inference_example.png
```

## Included Files & Status

- **`Image Classifier Project.ipynb`**: Main notebook containing the image classification workflow and experimentation.
- **`data_utils_py.py`**: Data loading and preprocessing utility functions.
- **`model_utils_py.py`**: Model definition, checkpointing, and utility functions.
- **`cat_to_name.json`**: Mapping from category indices to flower names.
- **`manual.yml`**: Configuration / manual reference file.
- **`assets/Flowers.png` & `assets/inference_example.png`**: Visual assets and sample inference output.
- **`train.py` & `predict.py`**: CLI script placeholders included in the submission archive (currently 0 bytes in the archive).

## Getting Started

1. **Extract and enter the project folder**
   Unzip `4366231-create-your-own-image-classifier.zip` and navigate into the project directory:
   ```bash
   unzip 4366231-create-your-own-image-classifier.zip
   cd Has362-AI-Programming-with-Python-Final-Project-Own-Image-Classifier--26760f8
   ```

2. **Set up your Python environment**
   Install your required packages (such as `torch`, `torchvision`, `numpy`, `matplotlib`, `Pillow`, and `jupyter`) and open the notebook:
   ```bash
   jupyter notebook "Image Classifier Project.ipynb"
   ```

## Upload to GitHub

Inside your project folder, initialize Git and push to your repository:

```bash
git init
git add .
git commit -m "Add Create Your Own Image Classifier project"
git branch -M main
git remote add origin [https://github.com/hasiniliyanawadu/Udacity-AWS--AI-Programming-with-Python-Nanodegree--Project-Create-Your-Own-Image-Classifier.git](https://github.com/hasiniliyanawadu/Udacity-AWS--AI-Programming-with-Python-Nanodegree--Project-Create-Your-Own-Image-Classifier.git)
git push -u origin main
```

## Acknowledgments

- **AWS AI & ML Scholarship Program** and **Udacity** (*AI Programming with Python Nanodegree*) for the project framework and guidelines.
````[cite: 1]
