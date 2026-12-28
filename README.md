# 🌾 Crop Insurance Scheme Analysis and Agricultural Resource Optimization System

## 📌 Project Overview

The Crop Insurance Scheme Analysis and Agricultural Resource Optimization System is a machine learning project designed to analyze agricultural insurance scheme coverage, crop-wise experimental activities, and agricultural resource distribution using the Fasli Year 1427 (2017–18) dataset.

The system estimates the number of agricultural experiments based on crop identity, cultivation season, and notified agricultural blocks.

The project integrates traditional Machine Learning, Artificial Neural Networks (ANN), Artificial Immune System (AIS), and Particle Swarm Optimization (PSO) to analyze agricultural patterns, optimize model parameters, and support data-driven agricultural resource planning.

---

## 📊 Model Performance Visualization

![Model Accuracy Graph](accuracy_graph.png)

The accuracy graph illustrates the regression performance of the implemented machine learning models using the R² score.

A higher R² score indicates better predictive performance. The graph represents regression performance rather than classification accuracy.

---

## 🎯 Project Objectives

- Analyze crop-wise agricultural insurance scheme coverage.
- Examine agricultural experimental activities across notified blocks.
- Identify crop-wise and season-wise agricultural patterns.
- Predict the number of agricultural experiments.
- Evaluate Machine Learning and Deep Learning models.
- Optimize regression hyperparameters using AIS and PSO.
- Compare traditional and bio-inspired optimization approaches.
- Generate agricultural insights through data visualization.
- Support exploratory agricultural resource planning.

---

## ✨ Key Features

- Automated Data Preprocessing
- Missing Value Detection
- Crop and Season Classification through Feature Extraction
- Agricultural Experiment Estimation
- Random Forest Regression
- Artificial Neural Network Regression
- Ridge Regression
- Artificial Immune System Optimization
- Particle Swarm Optimization
- Model Performance Comparison
- Correlation Heatmap Generation
- Actual versus Predicted Analysis
- Optimization Convergence Analysis
- Automated Model Serialization
- YAML and JSON Configuration Management
- CSV-Based Result Generation
- High-Resolution Data Visualization

---

## 📂 Dataset Description

The project uses the following dataset:

**crop_insurance_scheme_for_the_fasli_year_1427_2017_18.csv**

### Dataset Information

| Attribute | Description |
|---|---|
| Dataset Year | 2017–18 |
| Fasli Year | 1427 |
| Total Records | 20 |
| Original Columns | 7 |
| Dataset Type | Agricultural Insurance |
| Learning Approach | Supervised Regression |
| Target Variable | Number of Experiments |

### Dataset Attributes

| Column Name | Description |
|---|---|
| S.No | Unique record identifier |
| Name of the Crop | Crop name and cultivation season |
| Number of Blocks Notified | Number of notified agricultural blocks |
| Number of Experiments | Number of agricultural experiments conducted |
| Premium Collected | Insurance premium collected |
| Number of Beneficiaries | Number of farmers benefiting from the scheme |
| Amount Sanctioned (in Rs.) | Sanctioned financial assistance |

### Dataset Preprocessing

The dataset undergoes the following preprocessing operations:

- Removal of entirely missing columns.
- Removal of invalid records.
- Numerical data conversion.
- Crop name extraction.
- Cultivation season extraction.
- One-Hot Encoding.
- Standard Scaling.
- Training and testing data separation.

Premium Collected, Number of Beneficiaries, and Amount Sanctioned are entirely missing in the supplied dataset. These columns are excluded from model training rather than populated with artificial values.

---

## 🧠 Machine Learning Algorithms

### 1. Random Forest Regression

Random Forest Regression is an ensemble machine learning algorithm that combines multiple decision trees to estimate agricultural experiment counts.

#### Advantages

- Supports nonlinear relationships.
- Handles multiple input features.
- Reduces dependence on individual decision trees.
- Provides a useful baseline prediction model.

---

### 2. Artificial Neural Network (ANN)

The Artificial Neural Network learns relationships between crop identity, cultivation season, notified agricultural blocks, and experiment counts.

The model uses fully connected layers and a log-transformed regression target to estimate the number of experiments.

#### Advantages

- Learns nonlinear relationships.
- Supports numerical and categorical features after preprocessing.
- Provides an alternative to traditional regression models.
- Supports model serialization using H5 format.

---

### 3. Ridge Regression

Ridge Regression is a regularized regression algorithm that applies an L2 penalty to model coefficients.

The algorithm serves as the underlying regression model for AIS and PSO optimization.

#### Advantages

- Helps control model complexity.
- Supports small datasets.
- Improves numerical stability.
- Allows hyperparameter optimization.

---

## 🧬 Artificial Immune System (AIS)

Artificial Immune System is a bio-inspired optimization technique based on mechanisms of the biological immune system.

The implemented AIS uses a Clonal Selection approach to optimize Ridge Regression hyperparameters.

### AIS Workflow

1. Initialize the antibody population.
2. Evaluate antibody fitness.
3. Calculate antibody affinity.
4. Select high-affinity antibodies.
5. Generate antibody clones.
6. Apply somatic hypermutation.
7. Retain the best-performing antibodies.
8. Introduce random antibodies to maintain diversity.
9. Update the best solution.
10. Train the optimized regression model.

### AIS Configuration

| Parameter | Value |
|---|---|
| Population Size | 12 |
| Generations | 15 |
| Elite Antibodies | 4 |
| Random Immigrants | 3 |
| Cross-Validation Folds | 3 |
| Fitness Function | Mean Absolute Error |
| Optimization Objective | Minimize Prediction Error |

### AIS Generated Outputs

- ais_crop_insurance_model.h5
- ais_crop_insurance_model.pkl
- ais_config.yaml
- ais_model_metadata.json
- ais_accuracy_graph.png
- ais_heatmap.png
- ais_comparison_graph.png
- ais_results.csv
- ais_results_graph.png
- ais_predictions.csv
- ais_prediction_graph.png
- ais_convergence.csv
- ais_convergence_graph.png

---

## 🐦 Particle Swarm Optimization (PSO)

Particle Swarm Optimization is a population-based optimization algorithm inspired by the collective movement of birds and fish.

The PSO implementation optimizes Ridge Regression hyperparameters by updating particle positions and velocities according to personal and global best solutions.

### PSO Workflow

1. Initialize particle positions.
2. Initialize particle velocities.
3. Evaluate particle fitness.
4. Identify personal best positions.
5. Identify the global best position.
6. Update particle velocities.
7. Update particle positions.
8. Apply position and velocity boundaries.
9. Repeat until the maximum iterations are reached.
10. Train the optimized regression model.

### PSO Configuration

| Parameter | Value |
|---|---|
| Swarm Size | 12 |
| Maximum Iterations | 15 |
| Maximum Inertia Weight | 0.9 |
| Minimum Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.5 |
| Social Coefficient | 1.5 |
| Cross-Validation Folds | 3 |
| Fitness Function | Mean Absolute Error |
| Optimization Objective | Minimize Prediction Error |

### PSO Generated Outputs

- pso_crop_insurance_model.h5
- pso_crop_insurance_model.pkl
- pso_config.yaml
- pso_model_metadata.json
- pso_accuracy_graph.png
- pso_heatmap.png
- pso_comparison_graph.png
- pso_results.csv
- pso_results_graph.png
- pso_predictions.csv
- pso_prediction_graph.png
- pso_convergence.csv
- pso_convergence_graph.png

---

## ⚙️ System Architecture

```text
Agricultural Insurance Dataset
                |
                v
        Data Preprocessing
                |
                v
       Feature Engineering
                |
                v
        Train-Test Split
                |
                v
      Machine Learning Models
                |
       ---------------------
       |         |         |
       v         v         v
    Baseline    AIS       PSO
    Models   Optimization Optimization
       |         |         |
       ---------------------
                |
                v
        Model Evaluation
                |
                v
      Agricultural Predictions
                |
                v
      Visualization and Reports
                |
                v
       Resource Planning Insights
```

---

## 📈 Performance Evaluation Metrics

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted experiment counts.

A lower MAE indicates lower average prediction error.

### Root Mean Squared Error (RMSE)

Measures the square root of the average squared prediction error.

RMSE assigns greater importance to larger prediction errors.

### R² Score

Measures how well the regression model explains the variation in the target variable.

A higher R² score indicates better predictive performance. Negative R² scores are possible and are retained rather than artificially clipped.

---

## 📊 Model Performance Comparison

The following results were obtained using the supplied dataset and five held-out testing records.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Mean Baseline | 1507.52 | 1717.64 | -0.0678 |
| Ridge Regression | 175.37 | 301.50 | 0.9671 |
| AIS-Optimized Ridge | 849.84 | 1141.75 | 0.5282 |
| PSO-Optimized Ridge | 850.43 | 1141.88 | 0.5281 |

AIS and PSO improved their respective cross-validation fitness values during optimization. However, ordinary Ridge Regression performed better on the small held-out test set.

Random Forest and ANN performance metrics are generated separately by the baseline evaluation script.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| NumPy | Numerical Computation |
| Pandas | Data Processing |
| Scikit-learn | Machine Learning |
| TensorFlow | Deep Learning Framework |
| Keras | Neural Network Development |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Pickle | Model Serialization |
| HDF5 | Keras Model Storage |
| YAML | Configuration Management |
| JSON | Model Metadata Storage |
| Jupyter Notebook | Development Environment |

---

## 📁 Project Directory Structure

```text
Crop Insurance Scheme Analysis and Agricultural Resource Optimization System/
│
├── README.md
├── crop_insurance_scheme_for_the_fasli_year_1427_2017_18.csv
│
├── crop_insurance_training.py
├── crop_insurance_evaluation.py
├── ais_crop_insurance.py
├── pso_crop_insurance.py
│
├── crop_insurance_model.h5
├── crop_insurance_model.pkl
├── config.yaml
├── model_metadata.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── results.csv
├── results_graph.png
├── predictions.csv
├── prediction_graph.png
│
├── ais_crop_insurance_model.h5
├── ais_crop_insurance_model.pkl
├── ais_config.yaml
├── ais_model_metadata.json
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_results.csv
├── ais_results_graph.png
├── ais_predictions.csv
├── ais_prediction_graph.png
├── ais_convergence.csv
├── ais_convergence_graph.png
│
├── pso_crop_insurance_model.h5
├── pso_crop_insurance_model.pkl
├── pso_config.yaml
├── pso_model_metadata.json
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_results.csv
├── pso_results_graph.png
├── pso_predictions.csv
├── pso_prediction_graph.png
├── pso_convergence.csv
└── pso_convergence_graph.png
```

The model files, reports, and visualization files are generated by executing the corresponding Python scripts.

---

## 🚀 Installation and Setup

### Step 1: Install Python Dependencies

```bash
pip install numpy pandas scikit-learn tensorflow h5py matplotlib seaborn pyyaml
```

### Step 2: Prepare the Dataset

Place the following CSV file inside the project directory:

```text
crop_insurance_scheme_for_the_fasli_year_1427_2017_18.csv
```

Place all four Python scripts in the same directory.

Update the `BASE` path in the Python scripts if the project is stored in a different location.

### Step 3: Train Machine Learning Models

```bash
python crop_insurance_training.py
```

### Step 4: Generate Performance Results and Visualizations

```bash
python crop_insurance_evaluation.py
```

### Step 5: Execute AIS Optimization

```bash
python ais_crop_insurance.py
```

### Step 6: Execute PSO Optimization

```bash
python pso_crop_insurance.py
```

---

## 📦 Generated Model Files

| File Format | Purpose |
|---|---|
| .h5 | Keras Model Storage |
| .pkl | Machine Learning Model and Preprocessor |
| .yaml | Hyperparameter Configuration |
| .json | Model Metadata and Evaluation Metrics |
| .csv | Results and Predictions |
| .png | Graphical Visualizations |

The AIS and PSO H5 files represent the optimized Ridge models in Keras format. Their corresponding PKL files retain the fitted preprocessing pipelines.

---

## 📉 Generated Visualizations

### Accuracy Graph

Displays the R² performance of different regression models.

### Correlation Heatmap

Visualizes the statistical relationship between notified agricultural blocks and experiment counts.

### Comparison Graph

Compares MAE and RMSE across the implemented models.

### Results Graph

Displays actual versus predicted agricultural experiment counts.

### Prediction Graph

Shows crop-wise estimated experiment counts alongside observed values.

### Convergence Graph

Visualizes the optimization progress of AIS and PSO across generations or iterations.

All generated graphs are saved at 300 DPI resolution.

---

## 🌍 Real-World Applications

- Agricultural Insurance Scheme Analysis
- Agricultural Experiment Planning
- Crop-wise Coverage Analysis
- Agricultural Resource Planning Support
- Agricultural Policy Research
- Government Agricultural Data Analytics
- Intelligent Agricultural Decision-Support Systems
- Bio-Inspired Optimization Research
- Agricultural Machine Learning Applications

---

## ⚠️ Project Limitations

- The dataset contains only 20 agricultural records.
- Historical data is limited to a single agricultural year.
- Insurance premium, beneficiary, and sanctioned amount information is unavailable.
- The held-out test set contains only five records.
- The model estimates experiment counts rather than actual insurance claims or payouts.
- Practical agricultural resource allocation requires additional budget, land, weather, crop loss, and administrative information.

---

## 🔮 Future Enhancements

- Integration of multi-year crop insurance datasets.
- District-wise agricultural insurance analysis.
- Integration of rainfall and weather information.
- Incorporation of agricultural production and yield data.
- Insurance premium and claim estimation using suitable financial datasets.
- Development of a Streamlit-based interactive dashboard.
- Geographical Information System integration.
- Advanced agricultural demand forecasting.
- Budget-constrained agricultural resource allocation.
- Integration with IoT-based agricultural monitoring systems.
- Enhanced hybrid AIS-PSO optimization techniques.
- Cloud-based model deployment.

---

## 🏁 Conclusion

The Crop Insurance Scheme Analysis and Agricultural Resource Optimization System demonstrates the application of Machine Learning, Deep Learning, and Bio-Inspired Optimization in agricultural data analysis.

By combining Random Forest Regression, Artificial Neural Networks, Ridge Regression, Artificial Immune System, and Particle Swarm Optimization, the system provides a reproducible framework for agricultural experiment estimation, performance comparison, and exploratory agricultural resource planning.

The project generates reusable machine learning models, detailed performance reports, numerical predictions, and high-resolution visualizations while recognizing the limitations of the available agricultural dataset.

---

## 🏷️ Keywords

#AI #ArtificialIntelligence #MachineLearning #DeepLearning #DataScience #Python #Agriculture #CropInsurance #AgriculturalAnalytics #ResourceOptimization #ArtificialImmuneSystem #AIS #ParticleSwarmOptimization #PSO #RandomForest #RidgeRegression #NeuralNetworks #TensorFlow #Keras #ScikitLearn #DataVisualization #PredictiveAnalytics #BioInspiredOptimization #SmartAgriculture #AgriculturalTechnology #ResearchProject
