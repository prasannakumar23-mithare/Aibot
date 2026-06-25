# Butterfly AI Chatbot

A simple Flask-based chatbot UI with multiple conversation modes such as coding, study, interview, content, and resume review.

## Features
- Calm and friendly AI assistant experience
- Mode-based prompts for different tasks
- Responsive web chat interface

## Setup
1. Clone the repository
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirement.txt
   ```
3. Create a `.env` file using `.env.example` and add your OpenAI API key.
4. Run the app:
   ```bash
   python app.py
   ```

## Environment Variable
Create a `.env` file with:
```env
OPENAI_API_KEY=your_openai_api_key_here
```
