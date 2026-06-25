# 🎥 YouTube API Learning Recommendation System | AI-Powered Recommendation System using NLP & Graph Theory

> An intelligent learning recommendation system that transforms YouTube into a structured learning platform by combining the **YouTube Data API, Natural Language Processing (NLP), Sentiment Analysis, and Graph Theory** to generate personalized learning paths.

> **"The goal isn't to watch more YouTube. It's to waste less time and actually learn."**

---

# 📌 Project Overview

Searching for educational content on YouTube often results in information overload, making it difficult to identify the best learning sequence.

This project automatically curates, scores, and sequences educational videos into a structured learning roadmap using community feedback, NLP, and graph analytics.

Instead of simply recommending the most popular videos, the system prioritizes quality, prerequisite relationships, and community sentiment to create an optimized learning experience.

---

# 🎯 Business Problem

YouTube hosts hundreds of millions of educational videos, but lacks a structured learning framework.

Common challenges include:

* Too many search results
* Outdated tutorials ranking highly
* No prerequisite learning sequence
* Popularity does not always indicate quality
* Learners spend more time searching than learning

This project addresses these issues by generating an intelligent learning path tailored to any topic.

---

# 🎯 Project Objective

Develop an AI-powered recommendation engine that:

* Fetches educational videos using the YouTube Data API
* Evaluates community sentiment through comment analysis
* Extracts meaningful topics using NLP
* Models relationships between videos with graph theory
* Produces a visual, structured learning roadmap

---

# ⚙️ System Workflow

```text
User Topic
      │
      ▼
YouTube Data API
      │
      ▼
Fetch Videos + Metadata + Comments
      │
      ▼
NLTK VADER Sentiment Analysis
      │
      ▼
TF-IDF Keyword Extraction
      │
      ▼
NetworkX Graph Construction
      │
      ▼
Learning Path Visualization
```

---

# ✨ Key Features

## 🔍 Intelligent Video Discovery

* Retrieves relevant educational videos using the YouTube Data API.

---

## 💬 Community Sentiment Scoring

* Uses VADER sentiment analysis on YouTube comments.
* Measures learner satisfaction beyond simple like counts.

---

## 🧠 NLP-Based Topic Analysis

* Extracts meaningful keywords from video titles and descriptions using TF-IDF.
* Identifies topical similarities between videos.

---

## 🕸️ Graph-Based Learning Path

* Represents videos as nodes.
* Connects related concepts with directed edges.
* Models prerequisite-to-advanced learning progression.

---

## 📊 Learning Path Visualization

* Generates an interactive graph illustrating the recommended learning sequence.

---

## 🧹 Smart Quality Filtering

* Reduces the ranking of poorly received or outdated videos.
* Prioritizes community-approved educational content.

---

# 🛠️ Tech Stack

| Category        | Technology           |
| --------------- | -------------------- |
| Programming     | Python               |
| API             | YouTube Data API v3  |
| Data Processing | Pandas, NumPy        |
| NLP             | NLTK (VADER), TF-IDF |
| Graph Analytics | NetworkX             |
| Visualization   | Matplotlib           |
| Utilities       | isodate, re          |

---

# 🚀 Installation

## Clone Repository

```bash
git clone https://github.com/noopsd123/YouTube-Learning-Path-Generator.git
cd YouTube-Learning-Path-Generator
```

## Install Dependencies

```bash
pip install google-api-python-client pandas numpy nltk networkx matplotlib isodate
```

## Download NLTK Resources

```bash
python -c "import nltk; nltk.download('vader_lexicon')"
```

---

# ▶️ Usage

1. Open `YouTube_Learning_Pathway_Creator.ipynb`.
2. Add your YouTube Data API v3 key.
3. Enter any learning topic (e.g., Python, Machine Learning, Data Science).
4. Run all notebook cells.
5. Explore the generated learning path graph.

---

# 📊 Key Insights

### 📉 View Count ≠ Quality

Many highly viewed crash courses received lower sentiment scores than focused tutorials with fewer views.

---

### 🔗 Hidden Prerequisite Videos

Graph analysis uncovered bridge topics that traditional search often overlooks but are essential for understanding advanced concepts.

---

### 💬 Community Feedback Matters

Negative sentiment highlighted recurring learner issues such as:

* Outdated syntax
* Fast-paced explanations
* Missing prerequisite knowledge
* Lack of beginner-friendly instruction

These signals significantly improve recommendation quality.

---

# 🚀 Future Enhancements

* 🎙️ Transcript-Based Topic Modeling
* 🌐 Streamlit Web Application
* 📈 Graph Optimization Algorithms
* 🌍 Multi-language Sentiment Analysis
* 📄 PDF & Notion Export
* 🤖 LLM-Based Course Summaries

---

---

# 💼 Business Value

This project demonstrates practical applications of:

* API Integration
* Natural Language Processing
* Recommendation Systems
* Social Media Mining
* Graph Theory
* Data Visualization
* Educational Technology

---

# 📈 Project Outcome

Built an AI-powered recommendation system capable of:

* ✅ Automatically curating educational YouTube videos
* ✅ Ranking videos using community sentiment
* ✅ Discovering topical relationships with NLP
* ✅ Building structured learning pathways using graph analytics
* ✅ Visualizing personalized learning roadmaps

The project showcases how AI, NLP, and graph theory can improve educational content discovery and reduce information overload.

---

# 👨‍💻 Author

**Akshara Avinash Sarode**

**Data Analyst | Business Analyst | AI Enthusiast**

🔗 **LinkedIn:** https://www.linkedin.com/in/akshara-avinash-sarode/

---

