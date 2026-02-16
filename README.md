# **Low-Sugar Product Recommender using Deep Learning**

## **Project Overview**

This recommendation system utilizes **Deep Neural Networks (DNN)** to analyze nutritional datasets and suggest healthier, low-sugar product alternatives. By leveraging a Sequential model architecture, the system processes product categories through one-hot encoding to filter and recommend items that fall below a specific sugar intake threshold.

This tool is designed to assist users with specific dietary requirements, such as diabetics or health-conscious individuals, in discovering better product options within the same food category.

## **Project Context**

This project was developed as a **Freelance Commission**. It serves as a backend recommendation engine for a health-focused application, prioritizing data-driven nutrition analysis and personalized product discovery.

## **The Problem & Solution**

- **Informed Decision Making**: Consumers often find it difficult to quickly compare sugar content across hundreds of products in a single category.
- **Predictive Accuracy**: By using Neural Networks to handle normalized nutritional data, the system provides higher accuracy in product classification and health-based filtering.

## **Tech Stack**

- **Frameworks**: TensorFlow & Keras (Sequential API)
- **Libraries**:
  - **Scikit-learn**: For `MinMaxScaler` (data normalization) and `train_test_split`
  - **Pandas & NumPy**: For data cleaning, string manipulation, and array processing
  - **Matplotlib**: For visualizing training metrics such as Loss, MAE, and Accuracy

## **Key Features (Technical Highlights)**

- **Optimized Neural Network**: Features 3 hidden layers (256, 128, and 64 neurons) with **ReLU activation**, integrated with **L2 Regularization** and **Dropout** layers to prevent overfitting.
- **Automated Data Preprocessing**: Automatically cleans the `products_fixed.csv` dataset, handles missing values, and converts numeric intake formats.
- **Category Embeddings**: Converts categorical data into **One-Hot Vectors** to allow the model to process non-numeric category labels efficiently.
- **Dual Recommendation Logic**:
  - **Category-Based Recommender**: Provides the Top-N lowest sugar products within a specific category.
  - **Product-ID Matcher**: Suggests healthier alternatives (lower sugar) when a user selects a specific Product ID.
- **Advanced Training Callbacks**: Implements `EarlyStopping` and a `Learning Rate Scheduler` to optimize training time and ensure model convergence.

## **How to Run**

1. **Clone Repository**: `git clone https://github.com/desdjaja/product-recommendation.git`
2. **Setup Environment**: Install required libraries:
   `pip install tensorflow pandas scikit-learn matplotlib`
3. **Execute Notebook**: Open the file in the `notebooks/` folder via Google Colab or Jupyter Notebook and run the cells.
4. **Model Interface**: Enter a Product ID to receive instant healthier recommendations through the terminal.

## **Repository Structure**

- `notebooks/`: Contains the training logic and recommendation functions.
- `datasets/`: Includes the `products_fixed.csv` dataset.

## **My Role**

**Independent AI Developer**

- Architected the Deep Learning model and designed the nutritional data processing pipeline.
- Developed the filtering algorithms to recommend healthy product alternatives.
- Optimized model performance using Mean Absolute Error (MAE) metrics and regularization techniques.

<br>

_Developed by Des Djaja Mahesa_
