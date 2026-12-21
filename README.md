# MediBot

An AI-assisted medical symptom checker that predicts possible conditions from user-selected symptoms and visualizes the likelihood of each result.

> **Disclaimer:** MediBot is an educational/portfolio project. It is not a medical device and does not provide medical advice, diagnosis, or treatment. Always consult a qualified healthcare professional.

## Features
- Interactive symptom selection across 200+ symptoms
- Multi-stage inference combining a Random Forest classifier, decision trees, probabilistic inference, and rule-based filtering
- Risk-based likelihood visualization for predicted conditions
- Model metrics page showing evaluation results

## Tech stack
- **Frontend:** React 19, Vite, React Router, Zustand, Recharts
- **ML:** Python, scikit-learn, TensorFlow, Pandas, NumPy, Matplotlib
- **Backend:** Flask API serving model predictions

## Run locally
```bash
npm install
npm run dev
```
Then open the local URL Vite prints. Prediction features require the Flask model API to be running.

## How it works
1. The user selects symptoms in the UI.
2. The frontend sends the symptom vector to the model API.
3. The classifier returns ranked condition likelihoods.
4. Results and model metrics are rendered as interactive charts.
