# AI Personality Predictor - React + Flask Application

## 🚀 Complete Project Setup

### Prerequisites
- Python 3.8+ 
- Node.js 16+
- npm or yarn

### 🎯 Installation Steps

#### 1. Backend Setup (Flask + SQLite)

```bash
# Navigate to project root
cd FDM

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Install Python dependencies
pip install -r requirements.txt

# Run the Flask backend
python app.py
```

Backend will run on http://localhost:5000

#### 2. Frontend Setup (React)

```bash
# Navigate to React frontend folder
cd frontend-react

# Install Node dependencies
npm install

# Start the React development server
npm start
```

Frontend will run on http://localhost:3000

### 🏗️ Project Structure

```
FDM/
├── app.py                 # Flask backend with authentication & ML
├── requirements.txt       # Python dependencies
├── features.json         # ML feature definitions
├── joblib/              # Trained ML models
│   ├── final_gnb_personality_model.joblib
│   └── personality_label_encoder.joblib
├── personality_app.db   # SQLite database (auto-created)
└── frontend-react/      # React application
    ├── package.json
    ├── public/
    ├── src/
    │   ├── components/   # Reusable components
    │   ├── contexts/     # React context (auth)
    │   ├── pages/        # Page components
    │   ├── App.js
    │   └── index.js
    └── tailwind.config.js
```

### 🔧 Key Features Implemented

#### ✅ **Backend (Flask)**
- **JWT Authentication** - Secure login/signup with tokens
- **SQLite Database** - User accounts and test history storage
- **Enhanced ML API** - Confidence scores and detailed predictions
- **Personality Advice System** - Personalized recommendations
- **CORS Enabled** - Cross-origin requests from React frontend

#### ✅ **Frontend (React)**
- **Modern UI** - Tailwind CSS with animations
- **Authentication Flow** - Login/signup with protected routes
- **Interactive Test** - Step-by-step personality assessment
- **User Dashboard** - Statistics and recent tests
# AI Personality Predictor — React + Flask

This repository contains a full-stack React + Flask application that predicts a user's personality type from questionnaire inputs using a trained machine learning model, records results, and provides history and suggestions for users.

**Live Demo**
- A hosted demo of the application is available at: https://herozeroyaaro.pythonanywhere.com/

**Key Capabilities**
- **Predict:** Accepts user answers to a personality questionnaire and returns a personality prediction using a trained Naive Bayes model.
- **Record:** Stores test results and metadata in a local database so users and admins can review history.
- **View Records:** Users can view their past test results and related suggestions in the web UI.
- **Suggestions:** The app provides tailored suggestions/insights based on the predicted personality.

**Repository Layout**
- `app.py`: Flask backend serving prediction endpoints, record storage, and authentication hooks.
- `retrain_model.py`: Script to retrain the ML model from data and write updated model artifacts to `joblib/`.
- `features.json`: Feature mapping used by the model and the frontend questionnaire.
- `joblib/`: Serialized model and label encoder blobs (`final_gnb_personality_model.joblib`, `personality_label_encoder.joblib`).
- `instance/`: Contains runtime data such as the SQLite DB (`personality_app.db`).
- `frontend-react/`: React frontend (UI, routing, pages, and components).

**Install & Run (Backend)**
1. Create a Python virtual environment and activate it.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Start the Flask backend (defaults to port 5000):

```powershell
python app.py
```

The backend provides prediction endpoints used by the React frontend.

**Install & Run (Frontend)**
1. From the repository root, change into the frontend folder and install node modules:

```powershell
cd frontend-react
npm install
```

2. Start the frontend dev server (defaults to port 3000):

```powershell
npm start
```

Open `http://localhost:3000` in your browser. The frontend communicates with the backend at `http://localhost:5000` by default — update the API base URL in `frontend-react/src` if your backend uses a different host/port.

**How It Works (High Level)**
- The frontend collects questionnaire answers and sends them to the Flask backend.
- The backend loads the serialized model from `joblib/final_gnb_personality_model.joblib` and the label encoder from `joblib/personality_label_encoder.joblib` to make predictions.
- Results (prediction label, probabilities, timestamp, user id if authenticated) are stored in the SQLite DB at `instance/personality_app.db` and are returned to the frontend for display.
- The frontend shows a result page with the predicted personality, tailored suggestions, and a history page where users can view past records.

**Retrain the Model**
- Add or prepare training data according to the schema expected by `retrain_model.py`.
- Run the retraining script to create updated model artifacts:

```powershell
python retrain_model.py
```

- This will overwrite the artifacts in `joblib/`. Update or redeploy backend if necessary.

**Notes & Recommendations**
- Sensitive binary artifacts like trained models and runtime DBs (`joblib/`, `instance/`) are currently in the repository for convenience; consider adding them to `.gitignore` and storing large/binary assets in a releases area or external storage for production.
- If you remove them from the repo after adding `.gitignore`, remember to remove them from history (for example: use `git rm --cached` and rewrite history carefully).
- For production deployment, secure the Flask app (HTTPS, proper CORS, authentication) and run the frontend build (`npm run build`) behind a static host or CDN.

**Development Tips**
- To test prediction locally, run both backend and frontend, complete the personality questionnaire, and inspect the record saved under `instance/personality_app.db`.
- To run linting or tests (if added), add appropriate scripts to the `frontend-react/package.json` and the repository root.

**Contributing**
- Improvements, bug fixes, and documentation updates are welcome. Create a fork, make changes on a feature branch, and open a pull request.

**License**
- Add a license file if you plan to open-source this project.

---
If you'd like, I can also add a short `.gitignore` to exclude runtime files (DB, model blobs) and amend the commit to remove those from the repo history — tell me if you want that next.