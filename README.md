
SPOTIFY GENRE CLASSIFICATION

1. Objective
   The objective of this project is to build a machine learning model capable of predicting the genre of a song using its audio and metadata features.

2. Dataset
   The dataset consists of audio features such as danceability, energy, loudness, tempo, and categorical features like artists and album names. The target variable is track_genre.

3. Data Preprocessing

* Missing values were handled appropriately.
* Numerical features were scaled using StandardScaler.
* Categorical variables were encoded using OneHotEncoder.
* Feature engineering techniques such as log transformation were applied to skewed variables.
* Less important features like mode and time_signature were removed.

4. Models Implemented
   The following models were trained and evaluated:

* Logistic Regression
* KNN
* Decision Tree Classifier
* SVC
* Random Forest
* XGBoost

Among these, XGBoost performed the best and further Feature Engineering was performed on it to improve the performance.

5. Model Optimization
   Hyperparameter tuning was performed using GridSearchCV with cross-validation. The best parameters for XGBoost were selected based on F1 score.

6. Evaluation Metrics
   The model was evaluated using:

* Accuracy
* Precision
* F1 Score

Final Model Performance:

* Accuracy: ~0.34
* Precision: ~0.34
* F1 Score: ~0.34

7. Final Model
   The final model selected was XGBoost due to its superior performance compared to other models.

8. Additional Observation (Post-Evaluation Insight, not implemented in final model)

An alternative evaluation approach was tested where all predictions outside the top 20 most frequent genres were grouped into a single class labeled “Other.” Under this modified setup, the model achieved significantly improved performance:

F1 Score: 76.5%
Accuracy: 82.4%
Precision: 77.2%

This suggests that reducing class granularity and consolidating low-frequency genres can substantially improve performance. However, this strategy was not implemented in the final model pipeline, and these results are based on post-evaluation experimentation only.

9. Conclusion

The model shows moderate performance due to the multiclass nature of the problem, where many genres have overlapping audio characteristics and some classes are underrepresented. This makes accurate classification challenging.

Future improvements could include better feature engineering, handling class imbalance, and reducing the number of target classes. However, these could not be fully explored due to time and computational constraints.

