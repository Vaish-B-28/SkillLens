# SkillLens

SkillLens is an AI-assisted recruitment platform designed to automate resume parsing, semantic candidate ranking, recruiter analytics, and interview scheduling within a unified workflow.

The system integrates Natural Language Processing (NLP), transformer-based semantic embeddings, recruiter analytics pipelines, and Google Calendar scheduling support to streamline recruitment operations.

---

# Features

- Resume upload and parsing
- Semantic candidate-job matching
- Candidate ranking dashboard
- Recruiter analytics and clustering
- Skill association analysis
- Google Calendar interview scheduling
- JWT-based authentication
- MongoDB Atlas integration
- FastAPI backend services

---

# Technology Stack

## Backend
- FastAPI
- Python
- MongoDB Atlas
- Motor (Async MongoDB Driver)

## NLP / ML
- Sentence-BERT (`all-MiniLM-L6-v2`)
- SpaCy
- LightGBM
- HDBSCAN
- Apriori Association Rule Mining

## Cloud / APIs
- AWS Textract
- AWS S3
- Google OAuth2
- Google Calendar API

## Frontend
- HTML
- CSS
- JavaScript

---

# System Workflow

1. Recruiters upload candidate resumes.
2. Resume text is extracted using AWS Textract or PDFMiner.
3. Candidate attributes are normalized and processed.
4. Sentence-BERT embeddings are generated for resumes and job descriptions.
5. Candidate-job similarity is computed using cosine similarity and Jaccard similarity.
6. Ranked candidate recommendations are displayed through recruiter dashboards.
7. Google Calendar integration enables interview scheduling.

---

# Similarity Metrics

## Cosine Similarity

\[
\cos(\theta)=\frac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}
\]

## Jaccard Similarity

\[
J(A,B)=\frac{|A\cap B|}{|A\cup B|}
\]

---

# Analytics Modules

- Candidate clustering using HDBSCAN
- Skill association mining using Apriori
- Fairness evaluation using IBM AIF360 metrics

---

# Project Structure

```text
SkillLens/
│
├── backend/
│   ├── analytics/
│   ├── auth/
│   ├── calendar_api/
│   ├── db/
│   ├── integrations/
│   ├── processing/
│   ├── resume/
│   ├── models/
│   └── main.py
│
├── frontend/
│   ├── js/
│   ├── css/
│   └── interview_schedule.html
│
└── README.md
```

---

# Installation and Setup

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/SkillLens.git
cd SkillLens
```

---

## 2. Create Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3. Install Backend Dependencies

```bash
cd backend
pip install -r requirements.txt
```

If `requirements.txt` is unavailable:

```bash
pip install fastapi uvicorn pymongo motor sentence-transformers \
spacy lightgbm scikit-learn hdbscan mlxtend boto3 \
pdfminer.six python-dotenv aif360 google-auth \
google-auth-oauthlib google-api-python-client
```

---

## 4. Configure Environment Variables

Create a `.env` file inside `backend/`:

```env
MONGO_URI=
MONGO_DB=
JWT_SECRET=

GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=

GOOGLE_SIGNIN_CLIENT_ID=
GOOGLE_SIGNIN_CLIENT_SECRET=
GOOGLE_SIGNIN_REDIRECT_URI=

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=
S3_BUCKET=

POSTGRES_URI=
POSTGRES_DIRECT=
```

---

## 5. Run Backend Server

```bash
cd backend
uvicorn main:app
```

Backend server will run on:

```text
http://127.0.0.1:8000
```

---

## 6. Run Frontend

Open:

```text
frontend/interview_schedule.html
```

or launch using VS Code Live Server.

---

# Google Calendar Integration

To enable interview scheduling:

1. Configure Google OAuth2 credentials in Google Cloud Console.
2. Add redirect URI:

```text
http://127.0.0.1:8000/calendar/oauth2callback
```

3. Start OAuth flow:

```text
http://127.0.0.1:8000/calendar/auth-url
```

4. Authenticate using a Google account.

---

# Resume Processing Pipeline

The backend supports:
- AWS Textract-based extraction
- PDFMiner fallback extraction
- semantic embedding generation
- candidate ranking
- recruiter analytics computation

---

# Recruiter Analytics

The analytics subsystem supports:
- candidate clustering,
- skill association analysis,
- fairness evaluation metrics,
- recruiter-facing dashboard summaries.

---

# Experimental Components

The project additionally includes:
- LightGBM-based prototype suitability scoring,
- embedding-assisted ranking,
- semantic similarity pipelines,
- fairness evaluation using IBM AIF360.

---

# Future Improvements

- Improved resume parsing robustness
- Larger recruiter-labelled datasets
- Enhanced ranking explainability
- Advanced fairness-aware ranking methods
- Real-time deployment scaling
- Multi-user recruiter collaboration
- Resume recommendation explainability

---

# Author

Vaishnavi Vijay Balkawade  
B.Sc. (Honours) Data Science and Artificial Intelligence  
Indian Institute of Technology Guwahati

---

# Disclaimer

This project was developed for academic and research purposes.  
Certain cloud-based integrations may require valid API credentials and active service availability.