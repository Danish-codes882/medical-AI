# MedCore AI - Virtual Medical Analysis Platform

## Overview
AI-driven virtual medical analysis platform built with Flask, scikit-learn, and vanilla JS. Features real-time web scraping from NHS, Mayo Clinic, MedlinePlus, and WHO for medical data, with ML-backed disease prediction using Logistic Regression, Linear Regression, and K-Means Clustering.

## File Structure (4 files only)
- `app.py` - Complete Flask backend: auth, scraping, ML pipeline, decision fusion, security decorators, SQLite DB
- `index.html` - Full page structure with auth, chat interface, symptom panel, risk meter, history
- `styles.css` - Premium glassmorphism UI with animated gradients, dark/light mode, responsive
- `script.js` - Frontend logic: auth flow, chat system, API calls, theme switching, animations

## Tech Stack
- **Backend**: Python 3.11, Flask, SQLite
- **ML**: scikit-learn (LogisticRegression, LinearRegression, KMeans)
- **Scraping**: requests, BeautifulSoup4 (NHS Inform, Mayo Clinic, MedlinePlus, WHO)
- **Frontend**: Vanilla HTML5/CSS3/JS, Inter font

## Architecture Layers
1. Request Validation (input sanitization decorator)
2. Authentication (password hashing, session management)
3. Scraping (deep page scraping + fallback knowledge base)
4. Feature Engineering (symptom vectorization)
5. ML Training + Inference
6. Decision Fusion Engine
7. Logging & Monitoring

## Running
- Server runs on port 5000
- Background threads handle scraping and model training on startup
- Database auto-creates on first run
