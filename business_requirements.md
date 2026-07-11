# 📋 OptiCrop - Business Requirements Document (BRD)

This document defines the functional and non-functional requirements for the **OptiCrop** recommendation engine.

---

## 1. Functional Requirements (FR)

### FR-1: Input Parameter Processing
- The system must capture **seven (7) input features**:
  - Nitrogen (N) concentration in soil.
  - Phosphorus (P) concentration in soil.
  - Potassium (K) concentration in soil.
  - Ambient Temperature (°C).
  - Relative Humidity (%).
  - Soil pH (0.0 to 14.0 scale).
  - Average Rainfall (mm).

### FR-2: Client-side Input Validation
- The Web UI must validate user inputs before submission:
  - Fields must not be empty.
  - Values must be valid decimal numbers.
  - pH values must fall in a scientifically valid range (typically 0 to 14).
  - Nutrients, humidity, temperature, and rainfall must be positive values.

### FR-3: Asynchronous Recommendation API
- The backend must expose a POST endpoint (`/predict`) accepting a JSON payload containing the 7 features.
- The backend must handle exceptions gracefully (e.g., malformed JSON, missing parameters) and return structured error messages instead of crashing.

### FR-4: Machine Learning Inference
- The system must load a serialized classifier (`model.pkl`) upon startup.
- The model must execute predictions in real-time using input metrics and map them to one of the 22 supported crop categories (e.g., Rice, Coffee, Jute, Mango, Apple).

### FR-5: User Interface (UI)
- A responsive homepage (`/`) outlining the system objectives and features.
- A dedicated prediction tool page (`/findyourcrop`) containing the submission form.
- An "About" page (`/about`) explaining the underlying science and target crops.
- Dynamic result presentation (loading spinner followed by the recommended crop card) without requiring a full page refresh.

---

## 2. Non-Functional Requirements (NFR)

### NFR-1: Accuracy & Reliability
- The underlying machine learning model must achieve a minimum testing accuracy of **95%** to ensure reliable, high-yield recommendation suggestions for farmers.

### NFR-2: Performance & Response Time
- The API response time for `/predict` must not exceed **500ms** under normal load conditions, preventing UX lag.

### NFR-3: Usability & Accessibility
- The interface must be responsive (adaptive to mobile, tablet, and desktop views).
- The language used should be clear and accessible to non-technical users.
- Call-to-action buttons (e.g., "Predict Your Crop") must be prominently displayed.

### NFR-4: Security
- Input sanitization must be enforced on the server side to protect the application against potential code injection or cross-site scripting (XSS) vectors.

### NFR-5: Maintainability & Extensibility
- The directory structure must clearly decouple the dataset, model notebook code, template views, and backend controllers.
- The code must support future scaling, such as linking weather API streams or fertilizer guidance systems.
