# AI Resume Analyzer & Job Recommendation System

A modern, responsive full-stack web application built with **FastAPI**, **Tailwind CSS**, and **Generative AI (Google Gemini)**. It works immediately out of the box in **Smart Local Analyzer mode** (even without an API key) and upgrades seamlessly to live **Gemini AI extraction** when you add your key.

## Features
- **Resume Upload & Parsing:** Upload PDF or TXT resumes (or paste text directly) with instant preview.
- **Skill & Keyword Extraction:** Auto-categorizes Core Skills, Soft Skills, and Missing / Recommended Skills.
- **Job Match Scoring Dashboard:** Animated SVG match ring plus progress bars for Skill Alignment, Experience Match, and Cultural Fit.
- **Top Job Recommendations:** Interactive job cards with salary, location, match %, and a **View Breakdown** modal showing matched skills vs. skill gaps.
- **Job Matcher & Analytics Tabs:** Live search/filter across roles and an in-demand skills chart.

## Quick Start

1. **Create & activate a virtual environment (recommended):**
   ```bash
   python -m venv venv
   # Windows:
   venv\Scripts\activate
   # macOS / Linux:
   source venv/bin/activate
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **(Optional) Enable Live Gemini AI:**
   Copy `.env.example` to `.env` and add your API key:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key
   ```

4. **Run the app:**
   ```bash
   python app.py
   ```
   Open **http://127.0.0.1:8000** in your browser.

## Project Structure
```
ai-resume-analyzer/
├── app.py              # FastAPI backend + PDF parser + Gemini & fallback scorer
├── jobs.json           # Seed job descriptions database
├── requirements.txt    # Python dependencies
├── .env.example        # Optional API key configuration
├── README.md           # Setup & usage guide
└── static/
    └── index.html      # Sleek Tailwind CSS dashboard UI
```
