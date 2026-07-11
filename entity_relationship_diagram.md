# 📐 OptiCrop - Entity Relationship Diagram (ERD)

This document provides a conceptual database schema and data relationship layout for **OptiCrop**. Since the current implementation runs purely in-memory using `model.pkl` and dataset files without a live SQL/NoSQL database connection, this diagram represents the logical relationships of the features and the recommended database architecture for production expansion.

### 🖼️ Visual ER Diagram
For environments that do not support rendering live Mermaid diagram code, you can view the visual ER Diagram image directly:
- **Image File:** [er_diagram.png](file:///c:/Users/sabya/Downloads/OptiCrop-main/OptiCrop-main/er_diagram.png)

---

## 1. Logical Data Model (Dataset Level)

This model illustrates how the inputs and outputs of the Machine Learning model interact. The dataset consists of soil parameters and environmental attributes that collectively classify the optimal crop.

```mermaid
erDiagram
    SOIL_METRICS {
        float nitrogen "Nitrogen ratio in soil (N)"
        float phosphorus "Phosphorus ratio in soil (P)"
        float potassium "Potassium ratio in soil (K)"
        float ph "pH value of the soil (0 to 14)"
    }

    ENVIRONMENTAL_METRICS {
        float temperature "Ambient temperature in Celsius"
        float humidity "Relative humidity percentage"
        float rainfall "Average rainfall in mm"
    }

    CROP {
        string name "Recommended crop label (PK)"
    }

    SOIL_METRICS ||--|| CROP : "determines suitability of"
    ENVIRONMENTAL_METRICS ||--|| CROP : "determines suitability of"
```

---

## 2. Production Database Schema (Proposed Extension)

For a production-grade deployment containing user management, history logging, and crop details, we propose the following relational schema:

```mermaid
erDiagram
    %% Entities
    USER {
        int user_id PK "Auto-incrementing Identifier"
        string username "Unique account handle"
        string email "Unique user email address"
        string password_hash "Securely salted password hash"
        timestamp created_at "User registration time"
    }

    CROP {
        int crop_id PK "Auto-incrementing Identifier"
        string crop_name "Name of crop (e.g. rice, maize)"
        string category "Cereal, pulse, fruit, or fiber crop"
        string description "General agronomic information"
        string growth_duration "Average days to harvest"
    }

    PREDICTION_LOG {
        int prediction_id PK "Unique log Identifier"
        int user_id FK "References USER"
        int crop_id FK "References CROP (predicted crop)"
        float input_n "Nitrogen level"
        float input_p "Phosphorus level"
        float input_k "Potassium level"
        float input_temp "Recorded temperature"
        float input_humidity "Recorded humidity"
        float input_ph "Recorded soil pH"
        float input_rainfall "Recorded rainfall"
        timestamp prediction_time "Timestamp of prediction request"
    }

    %% Relationships
    USER ||--o{ PREDICTION_LOG : "performs"
    CROP ||--o{ PREDICTION_LOG : "is recommended in"
```

### Schema Field Descriptions

#### 1. `USER` Table
- Stores farmer and user account profiles.
- `username` and `email` have unique constraints to prevent double registration.
- Passwords must be hashed using a modern scheme (e.g., bcrypt or Argon2) prior to storage.

#### 2. `CROP` Table
- Stores static information about target crops.
- The machine learning model output (e.g., `"coffee"`) matches `crop_name`. This allows the front end to pull additional details like `category`, `description`, and `growth_duration` when displaying recommendations.

#### 3. `PREDICTION_LOG` Table
- Stores every crop prediction requested by users.
- Tracks input parameters (`input_n`, `input_p`, etc.) alongside the final classification result (`crop_id`).
- Supports building a personalized history dashboard for farmers, letting them track recommendations over time or view trends.
