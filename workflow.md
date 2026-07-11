# 🔄 OptiCrop - Project Workflow

This document illustrates the end-to-end workflow of the **OptiCrop** application, dividing it into three core phases: **Model Development (Offline)**, **Web Server Initialization (Deployment)**, and **Prediction request-response (Runtime)**.

---

## 🗺️ Architectural Workflow Overview

The diagram below details the sequence from collecting data and training the machine learning model, to running the Flask server and recommending crops to the user.

```mermaid
flowchart TD
    %% Phase 1: Machine Learning
    subgraph Phase1 ["1. Machine Learning Workflow (Offline)"]
        A["Raw Data (dataset/Crop_recommendation.csv)"] --> B["EDA & Data Preprocessing (notebook/EDA.ipynb)"]
        B --> C["Train Machine Learning Models (notebook/train_model.ipynb)"]
        C --> D["Evaluate Performance (Accuracy, Precision, Recall)"]
        D -->|Best Model Chosen| E["Serialize Model to file (model.pkl)"]
    end

    %% Phase 2: Server Startup
    subgraph Phase2 ["2. Application Startup & Initialization"]
        E --> F["Start Flask Web Application (python app.py)"]
        F --> G["Load model.pkl in memory using Pickle"]
        G --> H["Server starts listening on http://127.0.0.1:5000"]
    end

    %% Phase 3: Runtime Interaction
    subgraph Phase3 ["3. Prediction Request & Response (Runtime)"]
        I["User visits /findyourcrop"] --> J["User enters Soil & Weather values"]
        J --> K["Client-side JavaScript Validation"]
        K -->|Valid Input| L["Send POST Request with JSON to /predict"]
        L --> M["Flask Handler: parse JSON into features array"]
        M --> N["Pass features to loaded ML model (model.predict)"]
        N --> O["Receive predicted crop label"]
        O --> P["Return JSON response: { 'success': true, 'crop': predicted_crop }"]
        P --> Q["JS displays recommendation on Web UI with animation"]
    end
```

---

## 🔍 Detailed Phase Breakdown

### Phase 1: Machine Learning & Serialization (Offline)
1. **Dataset Collection:** The system uses the dataset `Crop_recommendation.csv` (located in the `dataset/` directory), which consists of 2200 rows of crop records containing soil composition (Nitrogen, Phosphorus, Potassium, pH) and climate attributes (Temperature, Humidity, Rainfall) paired with corresponding optimal crop labels.
2. **Exploratory Data Analysis (EDA):** `notebook/EDA.ipynb` analyzes distributions, outliers, and feature-to-feature relationships (e.g., correlation matrix) using Pandas, Seaborn, and Matplotlib.
3. **Model Selection & Training:** In `notebook/train_model.ipynb`, multiple classifiers (such as Random Forest, Gaussian Naive Bayes, Support Vector Machines, and Decision Trees) are trained.
4. **Serialization:** The highest-performing model is exported to `model.pkl` in the project root using the python `pickle` library, allowing instant loading without retraining.

### Phase 2: Web Server Initialization
1. When `python app.py` is executed, the Flask web framework loads.
2. Flask immediately opens and reads `model.pkl` from disk, deserializing the classifier object into an in-memory variable `model`.
3. The server starts listening on Port `5000`.

### Phase 3: Live Recommendation Request
1. **User Interaction:** The user accesses the crop recommendation page (`/findyourcrop`) and enters value parameters:
   - **Nitrogen (N):** Essential for vegetative leaf growth.
   - **Phosphorus (P):** Essential for root development and flower/fruit growth.
   - **Potassium (K):** Enhances disease resistance and overall plant health.
   - **Temperature & Humidity:** Weather parameters that dictate transpiration and metabolic rates.
   - **Soil pH:** Affects nutrient availability to the roots.
   - **Rainfall:** Water requirements.
2. **Client Validation:** Frontend JS verifies that all inputs are filled and contain numeric values.
3. **API Communication:** Frontend JS sends an asynchronous HTTP POST request to `/predict` containing a JSON body:
   ```json
   {
     "N": "90",
     "P": "42",
     "K": "43",
     "temperature": "20.8",
     "humidity": "82",
     "ph": "6.5",
     "rainfall": "202.9"
   }
   ```
4. **Backend Processing:**
   - Flask reads the JSON payload.
   - Values are extracted and cast into a 2D NumPy array matching the model training features structure: `[[N, P, K, temperature, humidity, ph, rainfall]]`.
   - The method `model.predict(features)` executes in-memory inference.
   - The predicted crop label (e.g. `"rice"`) is returned.
5. **Output Presentation:** Flask sends back a JSON response. The client JavaScript intercepts this response, hides the loading animation, and renders the result dynamically.
