Project Title: Detection of Cardiovascular Diseases in ECG Images


## 1. HOW TO RUN THE CODE


Step 1: Open the project
Open the provided Jupyter Notebook (.ipynb file) using:
   Google Colab (recommended),  or
   Jupyter Notebook (Anaconda)

Step 2: Upload Dataset
- Ensure the ECG dataset is uploaded to the working directory.
- If using Google Colab:
  • Upload files manually OR
  • Mount Google Drive
  - dataset drive link https://drive.google.com/drive/folders/1b7DV1DWKHmo7RSxtrBU7-G5an6L7UFxk?usp=sharing
	- four type dataset files contains four classes separately.

Step 3: Install Dependencies
- Run the first cell (if provided) to install required libraries.

Step 4: Execute the Code
- Run all cells sequentially from top to bottom.
- The workflow includes:
  • Data loading
  • Data preprocessing
  • Feature extraction
  • Model training
  • Model Evaluation

Step 5: View Results
- Outputs include:
  • Accuracy
  • Classification Report
  • Predictions


## 2. DEPENDENCIES / SOFTWARE REQUIREMENTS


The project requires the following libraries:

- Python (>= 3.7)
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- PyTorch

For Google Colab:
- No installation needed (most libraries are pre-installed)

For local setup:
Run:
pip install numpy pandas matplotlib scikit-learn torch torchvision


## 3. BRIEF DESCRIPTION OF FILES

1. main(.ipynb) notebook
- This is the main file containing the complete implementation of the project. It includes:
 • Data preprocessing (loading and cleaning ECG data)
 • Feature extraction from ECG signals
 • Model building (CNN / ML models like SVM, Naive Bayes)
 • Training process and optimization
 • Evaluation metrics such as Accuracy, Precision, Recall, F1-score, and Confusion Matrix
 • Output/results showing predictions and overall model performance

