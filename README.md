# AI ATS Resume Analyzer

An AI-powered ATS (Applicant Tracking System) Resume Analyzer built using **Python**, **Streamlit**, and the **Google Gemini API**. The application compares a candidate's resume with a job description and provides an AI-generated evaluation, ATS match score, missing keywords, strengths, weaknesses, and overall feedback.

---

## 🚀 Features

- Upload Resume in PDF format
- Enter a Job Description
- AI-powered resume analysis using Google Gemini
- ATS Match Percentage
- Missing Keywords Detection
- Resume Strengths & Weaknesses
- Professional Feedback
- Simple and interactive Streamlit interface

---

## 🛠️ Tech Stack

- Python
- Streamlit
- Google Gemini API
- pdf2image
- Pillow
- python-dotenv

---

## 📂 Project Structure

```
AI-ATS-Resume-Analyzer/
│
├── app.py
├── requirements.txt
├── .env
├── README.md
└── sample_resume.pdf
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Tirth2065/ai-ats-resume-analyzer.git

cd ai-ats-resume-analyzer
```

### 2. Create Virtual Environment

Windows

```bash
python -m venv venv

venv\Scripts\activate
```

Mac/Linux

```bash
python3 -m venv venv

source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Setup Environment Variables

Create a `.env` file in the project root.

```
GOOGLE_API_KEY=YOUR_GEMINI_API_KEY
```

Replace `YOUR_GEMINI_API_KEY` with your actual Google Gemini API key.

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

The application will open automatically in your browser.

---

## 📸 How It Works

1. Upload your Resume (PDF).
2. Paste the Job Description.
3. Choose one of the following options:
   - Tell Me About the Resume
   - Percentage Match
4. Gemini analyzes the resume against the job description.
5. Receive AI-generated feedback.

---

## 📊 Output

The application provides:

- ATS Match Percentage
- Missing Keywords
- Resume Strengths
- Resume Weaknesses
- Overall Evaluation
- Professional Suggestions

---

## 📦 Dependencies

```
streamlit
google-generativeai
python-dotenv
pdf2image
Pillow
```

---

## 💡 Future Improvements

- Support multi-page resumes
- Resume ranking
- Skill gap analysis
- PDF report generation
- Download analysis report
- Resume improvement suggestions
- Multiple LLM support (Gemini/OpenAI)

---

## 👨‍💻 Author

**Tirthkumar Gabani**

GitHub: https://github.com/Tirth2065

---

## ⭐ If you found this project useful, consider giving it a Star!
