# Mental Health Chatbot

A Streamlit chat app that listens by text or voice, detects the emotion in each message, and replies with a supportive response from Google's Gemini model, which it can also speak aloud.

> **Not a substitute for professional care.** This is a student project that explores conversational AI. It cannot diagnose, treat or respond to an emergency. If you or someone you know is in crisis, contact local emergency services or a crisis line such as 988 in the United States.

## How it works

```
text or microphone input
        │
        ▼
speech-to-text (SpeechRecognition)          only for voice input
        │
        ▼
emotion detection (BERT emotion classifier)  top two emotions with scores
        │
        ▼
Gemini prompt = counsellor instructions + chat history + message + detected emotions
        │
        ▼
reply shown in the app, and spoken with pyttsx3 for voice input
```

## Features

- **Text and voice input.** Type a message, or press Speak and talk.
- **Emotion-aware replies.** Each message is classified with [`bhadresh-savani/bert-base-uncased-emotion`](https://huggingface.co/bhadresh-savani/bert-base-uncased-emotion), and the top two emotions are passed to the model with the message.
- **Conversation memory.** The chat history is kept for the session and sent with every turn.
- **Spoken responses.** Voice conversations are answered out loud.

## Tech stack

Python · Streamlit · Google Generative AI (Gemini) · Hugging Face Transformers · PyTorch · SpeechRecognition · pyttsx3

## Running it

You need Python 3.9 or later, a Google Generative AI API key, and a microphone for voice input.

```bash
pip install -r requirements.txt
cp .env.example .env    # then put your key in .env
streamlit run app.py
```

Open http://localhost:8501. The first run downloads the emotion model, which takes a minute.

## Limitations and next steps

- The app calls the `gemini-pro` model name, which Google has since retired; update the model name in `app.py` to a current Gemini model before running.
- Voice input and output use the machine's own microphone and speakers, so they work when run locally and not on a hosted deployment.
- Replies are generated text and can be wrong or unhelpful. Adding crisis-keyword detection that surfaces helpline information is the most important next step.
