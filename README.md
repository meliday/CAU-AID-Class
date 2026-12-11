
# KNN Iris Classifier

This project demonstrates a K-Nearest Neighbors (KNN) classifier for the Iris dataset. The application allows users to:
1. Tune the hyperparameter `k` (number of neighbors).
2. Evaluate the model's performance (accuracy and balanced accuracy).
3. Predict the iris species based on user-provided input.

## Features
- Hyperparameter tuning for KNN (`k` selection).
- Model training and evaluation.
- Console-based user input for custom predictions.
- Performance metrics: Accuracy and Balanced Accuracy.

## Requirements
Ensure you have the following installed:
- Python 3.x
- pandas
- scikit-learn

## Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/meliday/CAU-AID-Class.git
   ```
2. Navigate to the project directory:
   ```bash
   cd CAU-AID-Class
   ```
3. Install required libraries:
   ```bash
   pip install -r requirements.txt
   ```
4. Ensure the `iris.csv` dataset is available in the project directory.


## Usage
1. Run the script:
   ```bash
   python lec13_base.py
   ```
2. Enter the number of neighbors (`k`) when prompted.
3. View the model's accuracy and balanced accuracy in the console.
4. Input `sepal.length` and `petal.length` in the format `value1,value2` to predict the iris species.
5. (Optional) Run the Streamlit web app:
   ```bash
   streamlit run lec13_streamlit.py
   ```

## Example
### Console Interaction:
```
Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.92
Balanced Accuracy: 0.94
Enter the sepal.length and petal.length for the iris in the format 'sepal_length,petal_length': 5.1,1.8
Predicted Label:  Setosa
```

## Notes
- The model uses only two features: `sepal.length` and `petal.length`.
- The data is split with `train_test_split(random_state=1)`, so results are reproducible.
- Tested with Python 3.10 in a conda virtual environment.

## License
This project is licensed under the MIT License.

## Author
[Seonghun Kim](https://github.com/meliday)

---