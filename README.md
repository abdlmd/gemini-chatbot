# Gemini Chatbot 🤖

A simple chatbot built with **Google Gemini 2.5 Flash** and **Gradio**.  
It streams responses word by word, making it feel more interactive.

## 🚀 Features
- Uses **Gemini 2.5 Flash** via Google’s `google-genai` SDK  
- Maintains chat history automatically  
- Streams responses live into a chat UI powered by **Gradio**  

## 📦 Installation

Clone the repo and install dependencies:

```bash
git clone https://github.com/your-username/gemini-chatbot.git
cd gemini-chatbot
pip install -r requirements.txt
```

## 🔑 Setup

Get your Gemini API key and create a `.env` file in the project root:

```bash
GEMINI_API_KEY=your_api_key_here
```

## ▶️ Usage

Run in **JupyterLab**:

```python
gr.ChatInterface(fn=chatGemini, type="messages").launch()
```
