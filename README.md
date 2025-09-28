# Legal Evidence Assistant (Capstone Project)

##  Abstract
The **Legal Evidence Assistant** is an AI-powered tool designed to help organize and analyze evidence in cases of discrimination, retaliation, and blacklisting.  

It combines **document preprocessing, TF-IDF similarity search, and advanced prompting strategies** (Chain-of-Thought, Self-Consistency, and Verification) to transform raw case files into actionable insights.  

A simple **Streamlit UI** enables users to upload evidence, build searchable indexes, and ask case-specific questions, with results that are concise, verifiable, and source-linked.  

This project demonstrates not only technical mastery of AI/ML fundamentals but also creativity in applying them to a **real-world legal evidence workflow**, with extensions for **timeline generation** and **affidavit drafting**.

---

##  Overview
The **Legal Evidence Assistant** helps process and analyze evidence in cases of discrimination, retaliation, and blacklisting.  

It demonstrates mastery of:
- **Machine learning fundamentals**  
- **NLP preprocessing & TF-IDF search**  
- **Advanced prompting strategies** (CoT, Self-Consistency, Verification)  
- **Practical UI development with Streamlit**  

---

##  Features
-  **Upload & manage evidence** (`.pdf`, `.txt`, `.md`)  
-  **TF-IDF + cosine similarity** for context-aware retrieval  
-  **Chain-of-Thought reasoning** → structured, step-by-step answers  
-  **Self-Consistency** → multiple reasoning paths → consensus  
-  **Verification** → ensures answers align with available evidence  
-  **Artifacts**:
  - Preprocessing report (`results/analyses/`)  
  - Answer exports (`results/evaluations/last_answer.txt`)  
  - Case packets for timelines & affidavits (`results/case_packets/`)  

---

##  Installation

### 1. Clone the repository
```bash
git clone https://github.com/Ralvey1/legal_evidence_assistant.git
cd legal_evidence_assistant
```

### 2. Create a virtual environment

```bash
# Windows

python -m venv venv
venv\Scripts\activate

# macOS/Linux

python -m venv venv
source venv/bin/activate
```
### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Set up environment variables
Copy .env.example → .env and update keys/paths as needed:
```bash

cp .env.example .env

```

## Usage
### 1. Build the index
```bash
cd ingestion
python ingest.py
cd ..
```

### 2. Run the app
```bash 
streamlit run app.py
```


A local web page will open (default: http://localhost:8501)
).

## Project Structure
 ```bash
legal_evidence_assistant/
├── ingestion/               # Document ingestion & preprocessing
│   ├── ingest.py
│   ├── query.py
│   ├── requirements.txt
│   └── .env.example
│
├── index/                   # Auto-generated after running ingest.py
│   ├── main.faiss
│   └── meta.json
│
├── legal_content/           # Statutes, regulations, guidance
│
├── results/                 # Summaries, analyses, evaluations
│
├── app.py                   # Streamlit app
├── README.md
└── .gitignore
```

 Next Steps

* Add whistleblower/EEOC deadline calculator

* Integrate affidavit template with evidence snippets

* Implement timeline visualization

* Extend search with advanced reasoning strategies


---
## Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---
## License

This project is licensed under the MIT License – see the LICENSE
 file for details.

 ---

### Acknowledgements

* Streamlit – for the interactive UI

* FAISS – for efficient similarity search

* SentenceTransformers – for local embeddings

* scikit-learn – for TF-IDF vectorization

* Rama and mentors & peers in AI Fundamentals / Code Louisville


