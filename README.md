# Clinical Trial Site Prediction

## Overview

Clinical Trial Site Prediction is a Streamlit-based web application developed to assist in clinical trial planning by analyzing historical clinical trial data. The application enables users to select trial-related parameters and estimate important trial timeline metrics.

The project demonstrates how clinical trial data can be utilized to support data-driven decision making in pharmaceutical research and healthcare analytics.

---

## Features

- Interactive web interface using Streamlit
- User-friendly dropdown selection
- Clinical trial parameter selection
- Predicts trial duration metrics
- Lightweight and easy to run
- CSV-based dataset
- Simple and clean interface

---

## Technologies Used

- Python
- Streamlit
- Pandas
- NumPy

---

## Project Structure

```
Clinical-Trial-site-prediction/
│
├── app.py
├── updated_data.csv
└── README.md
```

---

## Dataset

The application uses the dataset:

```
updated_data.csv
```

The dataset contains historical clinical trial information including:

- Study Code
- Development Unit
- Study Status
- Phase
- Pediatric Only
- New Indication
- Blinding
- Clinical Trial Timeline
- CTT-FP Weeks
- FP-FSI
- Additional trial attributes

---

## Application Workflow

1. Load the clinical trial dataset.
2. Extract unique values from important columns.
3. Display dropdown menus for user input.
4. User selects trial characteristics.
5. Application predicts estimated timelines.
6. Display predicted values.

---

## Input Parameters

The user selects:

- Development Unit
- Phase
- Study Status
- New Indication
- Blinding
- Pediatric Only

---

## Output

The application displays:

- CTT-FP Weeks
- FP-FSI Weeks
- Total Weeks

---

## Installation

### Clone the repository

```bash
git clone https://github.com/shambavi-10/Clinical-Trial-site-prediction.git
```

---

### Move into the project directory

```bash
cd Clinical-Trial-site-prediction
```

---

### Install dependencies

```bash
pip install streamlit pandas numpy
```

---

### Run the application

```bash
streamlit run app.py
```

---

## Dependencies

```
streamlit
pandas
numpy
```

You can also create a requirements.txt file containing:

```
streamlit
pandas
numpy
```

Then install using:

```bash
pip install -r requirements.txt
```

---

## Sample User Flow

1. Open the application.
2. Click **Get Started**.
3. Select:

   - Development Unit
   - Phase
   - Study Status
   - New Indication
   - Blinding
   - Pediatric Only

4. Click **Predict**.
5. View the predicted timeline values.

---

## Future Improvements

- Replace placeholder predictions with a trained Machine Learning model.
- Model serialization using Pickle or Joblib.
- Support multiple ML algorithms.
- Add model evaluation metrics.
- Include graphical visualizations.
- Deploy using Streamlit Cloud.
- Add authentication.
- Improve UI design.
- Enable CSV upload for batch prediction.
- Integrate real-world clinical datasets.

---

## Libraries Used

```python
import streamlit as st
import pandas as pd
import numpy as np
```

---

## Author

**Shambavi P**

GitHub:
https://github.com/shambavi-10

---

## License

This project is intended for educational and learning purposes.

---

## Note

The current implementation demonstrates the application interface and workflow. The prediction values are generated using placeholder random numbers. These can be replaced with predictions from a trained Machine Learning model for real-world clinical trial site prediction.
