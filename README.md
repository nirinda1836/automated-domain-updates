# 🚀 Automated Domain Updates (AI-Powered Content Aggregator)

An AI-powered full-stack content aggregator designed to collect, filter, score, and summarize real-time technical updates across fields like **Artificial Intelligence, Web Development, and Data Structures & Algorithms (DSA)**.

## 📌 Project Overview
**Automated Domain Updates** combats information overload by aggregating news feeds, resolving source URLs (`decode_gnews.py`), ranking articles via relevance logic (`signal_score.py`), and generating AI-driven summaries stored in a lightweight SQLite database.

## ✨ Key Features
* **Multi-Domain Aggregation:** Curates and categorizes updates across AI, Web Development, and DSA.
* **URL Decoding & Signal Scoring:** Resolves redirected links and applies relevance scoring to prioritize high-value content.
* **AI-Powered Summarization & Storage:** Delivers concise summaries saved in a relational SQLite database for quick insights.

## 🛠 Tech Stack
* **Frontend:** React, JavaScript (ES6+), Vite, HTML5, CSS3
* **Backend:** Python, Flask, REST APIs
* **Database & AI:** SQLite, NLP Summarization Models, Custom Signal Scoring APIs
* **DevOps & Tooling:** Git, GitHub, Automation Scripts (`setup.sh`, `setup.bat`)

## 📂 Project Structure
```text
automated-domain-updates/
├── backend/ & services/  # Core logic, feed fetching, URL decoding, and AI summarization
├── src/ & public/        # React + Vite frontend components and assets
├── app.py                # Main Flask application entry point
├── decode_gnews.py       # News URL decoder module
├── signal_score.py       # Article relevance scoring engine
└── setup.sh / setup.bat  # Automated setup scripts for Unix and Windows
```

## ⚙️ Installation & Setup
1. **Clone the Repository:**
   ```bash
   git clone https://github.com
   cd automated-domain-updates
   ```
2. **Backend Setup:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
   ```
3. **Frontend Setup:**
   ```bash
   npm install
   npm run dev
   ```

## 👨‍💻 Author
**Komara Nirinda**
* **GitHub:** [@nirinda1836](https://github.com)
* **LinkedIn:** [Komara Nirinda](https://linkedin.com)
* **LeetCode:** [[nirinda](https://leetcode.com/u/nirinda/)]
