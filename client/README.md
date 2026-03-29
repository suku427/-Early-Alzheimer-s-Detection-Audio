# 🧠 CogniCare: Alzheimer's Early Detection Using NLP on Speech Recognition

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)

## 📌 Project Overview
CogniCare is a full-stack web application designed to aid in the early detection of Alzheimer's disease. By utilizing AssemblyAI's advanced speech-to-text models and Natural Language Processing (NLP), the application analyzes speech patterns, pauses, and linguistic markers from patient audio recordings to predict the likelihood of cognitive decline.

## ✨ Key Features
- **Real-Time Audio Recording:** Custom React UI for seamless in-browser voice recording.
- **High-Accuracy Transcription:** Integration with AssemblyAI's `universal-2` speech model for robust audio-to-text conversion.
- **NLP & Machine Learning:** Analyzes transcripts using trained predictive models (Naive-Bayes SVC, Random Forest, LSTM) to detect linguistic markers of Alzheimer's.
- **Instant Diagnostics:** Returns a clear, confidence-scored prediction (Positive/Negative) directly to the user interface.

## 🛠️ Tech Stack
- **Frontend:** React.js, Axios, HTML/CSS
- **Backend:** Python, Flask, Flask-CORS
- **Machine Learning:** Scikit-learn, Pandas, Spacy
- **External APIs:** AssemblyAI (Speech-to-Text)

---

## 🚀 Getting Started

Follow these instructions to set up and run the project locally.

### Prerequisites
- Node.js and npm installed
- Python 3.8+ installed
- A free API key from [AssemblyAI](https://www.assemblyai.com/)

### 1. Clone the Repository
```bash
git clone <repo-url>
cd Alzheimer-Detection
```

### 2. Backend Setup (Flask & ML Models)
Open a terminal and set up the Python environment:

```bash
# Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows use: venv\\Scripts\\activate

# Install the required Python packages
pip install -r requirements.txt
```
> **Note:** The backend is configured to run on port 5000 to prevent conflicts with the React development server.

### 3. Frontend Setup (React UI)
Open a second terminal window, navigate to the client folder, and install the Node dependencies.

```bash
cd client
npm install --legacy-peer-deps
```
> **Note:** The `--legacy-peer-deps` flag is required due to React 18 strict peer dependency checks.

### 4. Environment Variables
You must set up your environment variables for the application to communicate with AssemblyAI and your local Flask server.

Inside the `client` folder, create a new file named exactly `.env` and add the following:

```env
REACT_APP_ASSEMBLYAI_KEY=your_assemblyai_api_key_here
REACT_APP_PORT=5000
```

## 💻 Running the Application
You will need both the backend and frontend servers running simultaneously.


#### Terminal 1: Start the Backend
```bash
# From the root directory (make sure your venv is activated)
python backend/app.py
```
The Flask API will start running on http://localhost:5000.

#### Terminal 2: Start the Frontend
```bash
# From the /client directory
npm start
```
The React application will open in your browser at http://localhost:3000.


## 📊 Dataset & Model Performance
**Source:** DementiaBank (Pitt Corpus)

**Description:** Audio recordings of individuals describing the "Cookie Theft" picture. The dataset contains samples from both healthy control individuals and those diagnosed with Alzheimer's.

**Results:**
- The model achieved an overall accuracy of **84%**.
- The highest performing model utilized a **Naive-Bayes Support Vector Classifier (NB-SVC)**.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome!

```bash
# Fork the Project
# Create your Feature Branch
git checkout -b feature/AmazingFeature

# Commit your Changes
git commit -m 'Add some AmazingFeature'

# Push to the Branch
git push origin feature/AmazingFeature

# Open a Pull Request
```

## 📄 License
This project is licensed under the [MIT License](LICENSE) - see the LICENSE file for details.

