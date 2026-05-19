TriageNet — AI-Assisted Clinical Decision Support
==================================================

QUICK START
-----------
1. Python 3.9+ required.
2. pip install flask numpy scikit-learn pandas matplotlib seaborn
3. python app.py
4. http://127.0.0.1:5000

STRUCTURE
---------
app.py                  Backend + NumPy neural network
trained_weights.json    Pre-trained MLP weights (8 features)
triage_history.db       SQLite database (auto-created, auto-migrated)
triageNet.ipynb         Training & evaluation notebook
requirements.txt
templates/
  base.html             Shared layout
  landing.html          Landing page (Three.js 3D + features)
  dashboard.html        Clinical dashboard
  assess.html           Assessment form
  result.html           Triage result + medicine suggestions
  history.html          Assessment history
  detail.html           Individual assessment detail

ROUTES
------
/                   Landing page
/dashboard          Clinical dashboard
/assess             Assessment form (POST → result)
/history            Assessment history table
/assessment/<id>    Detail view
/clear              Clear all history (POST)

NEURAL NETWORK
--------------
Features (8): age, heart_rate, systolic_blood_pressure, oxygen_saturation,
              body_temperature, pain_level, chronic_disease_count, previous_er_visits
Architecture: 8 → Dense(32, ReLU) → Dense(16, ReLU) → Dense(4, Softmax)
Classes:      0=Non-Urgent  1=Less Urgent  2=Urgent  3=Immediate
Forward pass: Pure NumPy — Layer_Dense, Activation_ReLU, Activation_Softmax

MEDICINE SUGGESTIONS
--------------------
Rule-based engine for Class 0 (Non-Urgent) and Class 1 (Less Urgent) only.
Suggestions keyed on temperature, pain level, heart rate, and chronic disease count.
All logic in app.py: get_medicines().

DB MIGRATION
------------
app.py automatically migrates older database schemas via ALTER TABLE.
The database is created fresh if it does not exist.
