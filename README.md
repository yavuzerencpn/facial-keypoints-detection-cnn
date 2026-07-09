# Facial Keypoints Detection with CNN Regression

This project predicts facial keypoint coordinates from face images.

Unlike many image projects, this is not a classification task. The model tries to predict numerical coordinate values, so it is a computer vision regression problem.

## Business Problem

Facial keypoint detection is used in many real-world applications, such as:

- face alignment,
- camera filters,
- expression analysis,
- biometric preprocessing,
- augmented reality applications.

The goal of this project is to predict key points on a face image using a CNN model.

## Dataset

Source: [Facial Keypoints Detection on Kaggle](https://www.kaggle.com/competitions/facial-keypoints-detection)

The dataset is not included in this repository because it should be downloaded directly from Kaggle.

Main file used:

- `training.csv`

## Workflow

1. Load the training data.
2. Check missing values.
3. Remove rows with missing keypoint coordinates.
4. Convert image pixel strings into arrays.
5. Reshape images to `96x96x1`.
6. Prepare keypoint coordinate values as the target.
7. Build a CNN regression model.
8. Train the model with MSE loss.
9. Evaluate the model with MAE.

## Model

The model uses:

- `Conv2D`
- `MaxPooling2D`
- `Flatten`
- `Dense`
- output layer for coordinate prediction

## Results

The CNN regression model reached approximately:

| Metric | Result |
|---|---:|
| Validation MAE | 2.61 pixels |

## Key Takeaway

This model does not predict a class label. It predicts multiple numerical values, which makes the project different from a standard CNN classification task.

## What I Learned

This project helped me understand how CNNs can be used for regression, not only for classification. I also learned that image preprocessing is very important when pixel values are stored as text inside a CSV file.

## Files

- `facial-keypoints-detection-cnn.ipynb` - full notebook
- `README.md` - project summary
- `requirements.txt` - required Python libraries

## Tools

- Python
- TensorFlow / Keras
- Pandas
- NumPy
- Matplotlib

## Possible Improvements

- Visualize predicted keypoints on face images.
- Train for more epochs.
- Add dropout to reduce overfitting.
- Save the model and create a simple prediction app.
