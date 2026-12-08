# Gemini API – LLM Integration & Safety Experiments

## Overview

This project explores Generative AI application development using Google's Gemini API and Python.

It demonstrates how to interact with a Large Language Model (LLM), design prompts, classify customer queries, experiment with safety mechanisms, and build a basic AI chatbot.

## Technologies Used

- Python
- Google Gemini API
- Google GenAI SDK
- Google Colab
- Regular Expressions (Regex)

## Project Modules

| Module | Description |
|---|---|
| API Integration | Connect Python with Google's Gemini API |
| Reusable Completion Function | Create a reusable function for Gemini responses |
| Query Classification | Classify customer queries into predefined categories |
| Moderation & Safety | Explore Gemini's built-in safety mechanisms |
| Prompt Injection | Experiment with direct prompt injection attacks |
| Input Sanitization | Implement banned phrase filtering and input length validation |
| Text Cleaning | Clean unnecessary whitespace from user input |
| Chatbot Development | Build a basic chatbot using Gemini API |

## Key Concepts Learned

- Large Language Models (LLMs)
- Prompt Engineering
- System Instructions
- Text Classification
- Content Moderation
- Prompt Injection
- Input Validation
- API Integration
- Chatbot Development

## Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/gemini-api-llm-safety-chatbot.git
```

### 2. Install dependencies

```bash
pip install "google-genai>=2.34,<3"
```

### 3. Get a Gemini API Key

Generate an API key through [Google AI Studio](https://aistudio.google.com/).

### 4. Configure API Key

For Google Colab, add your API key to Colab Secrets using the name `GEMINI_API_KEY`.

```python
from google.colab import userdata
from google import genai

api_key = userdata.get("GEMINI_API_KEY")
client = genai.Client(api_key=api_key)
```

### 5. Run the Notebook

Open the notebook in Google Colab and execute the cells sequentially.

## Project Limitations

- Implements basic input validation rather than comprehensive security protection.
- Uses simple phrase matching for banned input detection.
- Does not implement Retrieval-Augmented Generation (RAG).
- Does not include production-grade monitoring or evaluation.

## Future Improvements

- Implement conversational memory.
- Add structured JSON output.
- Improve prompt injection testing.
- Add automated testing and error handling.
- Develop a RAG-based question-answering system.

## Disclaimer

This is an educational project created to understand Gemini API integration, LLM behaviour, and basic chatbot safety concepts. It is not intended for production deployment.

## Author

Created as part of my learning journey in Generative AI and Large Language Models.
