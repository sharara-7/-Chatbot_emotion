````md
# 🚀 EmpathyBot — Emotion-Aware RAG with Few-Shot Prompting (Text + Voice)

> 🏆 This repository is my official submission for the **Tips Hindawi Challenge (June–July) 2026**.

---

# 👤 Participant

| Field | Value |
|-------|-------|
| Full Name | Mostafa Sharara |
| Project Name | EmpathyBot — Emotion-Aware RAG with Few-Shot Prompting |
| GitHub Username | sharara-7 |
| Challenge Batch | June–July 2026 |
| Training Program | Large Language Models (LLMs) Program |
| Organization | Edrak for AI |

---

# 📖 Project Overview

EmpathyBot is an AI-powered chatbot that understands users' emotions and generates natural, supportive, and empathetic responses using **Retrieval-Augmented Generation (RAG)** and **Few-Shot Prompting**.

The chatbot supports both **text** and **voice** interaction. It first detects the user's emotional state using a fine-tuned DistilBERT model, retrieves the most relevant response templates using semantic search with FAISS, then generates a context-aware response using Google's FLAN-T5 model while applying multiple safety guardrails.

---

# ✨ Features

- 😊 Emotion detection using DistilBERT.
- 🔍 Advanced Retrieval-Augmented Generation (RAG).
- 🤖 Few-shot prompting with FLAN-T5.
- 🎤 Text and Voice input.
- 🧠 Semantic retrieval using FAISS.
- 🛡️ Safety guardrails and neutral fallback.
- 🎨 Interactive Streamlit interface.
- 👍 Feedback logging.
- 🌐 Colab-friendly deployment using ngrok or Cloudflare Tunnel.

---

# 🛠️ Technologies Used

- Python
- Streamlit
- LangChain
- Hugging Face Transformers
- DistilBERT
- Google FLAN-T5
- Sentence Transformers
- FAISS
- Whisper
- PyTorch

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/sharara-7/-Chatbot_emotion.git
```

Move into the project directory

```bash
cd -Chatbot_emotion
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
streamlit run python_files/streamlit_app.py
```

---

# 🚀 Usage

1. Launch the Streamlit application.
2. Type a message or use the microphone.
3. The chatbot detects the user's emotion.
4. FAISS retrieves the most relevant templates.
5. FLAN-T5 generates an empathetic response.
6. The interface displays the detected emotion, confidence score, retrieved templates, and generated response.

---



### What you'll see

- Emotion badge with confidence score.
- Top-3 retrieved templates (Transparent RAG).
- Tone switcher (Warm / Concise / Practical / Celebratory).
- Text and Voice input with a single microphone button.
- Safety disclaimer attached to every response.
- User feedback logging (👍 / 👎).

---

# 🧠 Models Used

## Emotion Detector

**Model**

`bhadresh-savani/distilbert-base-uncased-emotion`

A DistilBERT model fine-tuned for emotion recognition. It predicts the user's emotional state before response generation.

---

## RAG Embeddings

**Model**

`sentence-transformers/all-MiniLM-L6-v2`

A lightweight embedding model (384 dimensions) used for semantic similarity search inside the FAISS vector database.

---

## Generator (Few-Shot)

**Model**

`google/flan-t5-base`

An instruction-tuned language model that generates concise, empathetic responses from retrieved examples using Few-Shot Prompting.

---

## Speech-to-Text

**Model**

OpenAI Whisper

Converts spoken audio into text before processing.

Supported model sizes:

```text
tiny
base
small
medium
large
```

---

## Vector Store

FAISS

Stores sentence embeddings and retrieves the most semantically relevant response templates.

---

# 🧩 How It Works

The chatbot follows the pipeline below:

```text
User Input
     │
     ▼
Emotion Detection (DistilBERT)
     │
     ▼
FAISS Retrieval (MiniLM)
     │
     ▼
Few-Shot Prompt
     │
     ▼
FLAN-T5 Generator
     │
     ▼
Safety Layer
     │
     ▼
Empathetic Response
```

Processing Steps

1. Detect the user's emotion.
2. Map it into one of four categories:

   - Happiness
   - Sadness
   - Anger
   - Neutral

3. Retrieve the Top-3 most relevant templates using FAISS.
4. Build a Few-Shot prompt.
5. Generate an empathetic response with FLAN-T5.
6. Apply safety guardrails.
7. Display the final response together with emotion and confidence.

---

# 🧰 LangChain Usage

This project uses LangChain components throughout the RAG pipeline.

### Embeddings

- HuggingFaceEmbeddings

### Vector Store

- langchain_community.vectorstores.FAISS

### Retriever

- Similarity Search
- Optional MMR Retrieval

### Prompting

- PromptTemplate
- Few-Shot Prompting
- Tone-aware prompting

### LLM Wrapper

- HuggingFacePipeline

---

# 📁 Project Structure

```text
Chatbot_emotion/
│
├── Data/
│   ├── corpus.json
│   ├── corpus_clean.json
│   ├── faiss.index
│   ├── faiss_meta.pkl
│   ├── tweet_eval_emotion_clean.csv
│   └── tweet_eval_emotion_clean.parquet
│
├── python_files/
│   ├── voice/
│   │   ├── voice_utils.py
│   │   └── ui_utils.py
│   │
│   ├── empathybot_sprint_py.py
│   ├── server.py
│   └── streamlit_app.py
│
├── requirements.txt
└── README.md
```

---

# 📈 Results

- Successfully detects four emotion categories.
- Retrieves semantically similar templates using FAISS.
- Generates natural and context-aware empathetic responses.
- Supports both text and voice interaction.
- Displays transparent retrieval results.
- Provides a clean Streamlit interface with feedback collection.

---

# 🔮 Future Improvements

- Support additional emotions.
- Conversation memory.
- Cloud deployment.
- Multilingual support.
- Larger LLM integration.
- Personalized responses.

---

# 📚 About the Challenge

This project was developed as part of the **Tips Hindawi Challenge (June–July) 2026**.

The challenge was organized by **Tips Hindawi**, the internships department of **Edrak for AI**, to encourage participants to build practical AI projects, apply Large Language Model techniques, and publish professional GitHub repositories.

---

# 📄 License

This project is shared for educational and portfolio purposes.

---

# 👨‍💻 Author

**Mostafa Sharara**
````

