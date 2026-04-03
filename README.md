Developed a machine learning model to identify plant leaf diseases using image-based 
features without relying on deep learning. Implemented a complete pipeline including image 
preprocessing, feature extraction (color histograms, texture using HOG, PCA-based 
dimensionality reduction), and model training using SVM, Random Forest through 
GridSearchCV for hyperparameter tuning. Integrated model persistence using joblib to enable 
fast predictions without retraining. 
Preprocessed and analyzed the PlantVillage dataset (~20,000 leaf images) from Kaggle. 
Extracted handcrafted features (color + texture) for traditional ML models. 
Used Python, Pandas, Numpy, Cv2 python library and Google Colab  for data transformation 
and data cleaning. 
Built a reusable prediction script for single-image inference from saved models.. 
