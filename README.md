# 🤖 End-to-End QnA Chatbot GenAI

[![Python Version](https://img.shields.io/badge/Python-3.9+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![LangChain](https://img.shields.io/badge/LangChain-⚡-green?style=flat-square)](https://github.com/langchain-ai/langchain)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)](https://openai.com/)
[![Ollama](https://img.shields.io/badge/Ollama-black?style=flat-square)](https://ollama.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

This repository contains chatbot applications built using Large Language Models (LLMs). It demonstrates both cloud-based and local LLM deployments using OpenAI and Ollama.

---

## 🌟 Key Features

- **Multi-Model Integration**: Connects to premium cloud LLMs (via OpenAI) and open-source local LLMs (via Ollama).
- **Interactive UI**: Built with Streamlit, featuring dynamic parameter control (e.g., `Temperature` and `Max Tokens`) directly from the sidebar.
- **LangSmith Tracing**: Integrated tracking for debugging, latency auditing, and monitoring prompt chains.
- **Flexible Configuration**: API keys can be loaded securely from `.env` or provided dynamically via the application interface.

---

## 📂 Repository Structure

```text
EndToEndQnAChatbotGenAIApp/
│
├── 2-OpenAI Chatbot/
│   └── app.py               # Streamlit application utilizing OpenAI models
│
├── 3-Ollama Chatbot/
│   └── app.py               # Streamlit application utilizing local Ollama models
│
├── .env                     # Configuration file for environmental keys (e.g. LangSmith API keys)
├── .gitignore               # Version control exclusion file
├── Plan1.png                # Architecture flow for the OpenAI Chatbot
├── Plan2.png                # Architecture flow for the Ollama Chatbot
├── requirements.txt         # Project package dependencies
└── txt.txt                  # Notes / text placeholder
```

---

## 🧠 Chatbots Explanation

### 1. OpenAI Chatbot (`2-OpenAI Chatbot/app.py`)
This application utilizes LangChain's `ChatOpenAI` wrapper to connect to OpenAI's models (`gpt-4o`, `gpt-4-turbo`, `gpt-4`).
- **Input & Key Management**: The user inputs their OpenAI API key securely at runtime via a password field in the Streamlit sidebar.
- **Customizability**: Sidebar controls allow model selection and response fine-tuning (`Temperature`, `Max Tokens`).
- **Use Case**: Best for highly accurate cloud-based LLM generation.

### 2. Ollama Chatbot (`3-Ollama Chatbot/app.py`)
This application operates completely offline/locally by using the `Ollama` integration to run local open-source models (such as `mistral`).
- **Privacy & Costs**: Run queries locally with zero API cost and full data privacy.
- **Configurability**: Sidebar controls for choosing local open-source models and adjusting model generation parameters.
- **Use Case**: Best for localized workflows, offline prototyping, and privacy-centric deployments.

---

## 🛠️ Technologies Used

- **Python**: The core language used to write the apps.
- **LangChain**: Framework for building context-aware applications with LLMs.
- **OpenAI API**: The interface to OpenAI's GPT models.
- **Ollama**: Desktop/local application for running open-source models.
- **Streamlit**: Renders interactive web interfaces for both chatbots.

---

## 📋 Prerequisites

Before running the applications, ensure you have the following:

- **Python 3.9+** installed on your system.
- An **OpenAI API Key** (if you want to run the OpenAI chatbot).
- **Ollama** installed on your system (if you want to run the local Ollama chatbot).
  - Download Ollama from [ollama.com](https://ollama.com).
  - Pull your preferred model (e.g., Mistral) using the terminal:
    ```bash
    ollama pull mistral
    ```

---

## 🚀 Installation & Setup

1. **Clone the Repository**
   ```bash
   git clone <repository-url>
   cd EndToEndQnAChatbotGenAIApp
   ```

2. **Create and Activate a Virtual Environment**
   - **Windows (PowerShell)**:
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```
   - **macOS/Linux**:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment Variables**
   Create a `.env` file in the root directory (or use the existing one) to set up LangSmith tracing and monitor your chains:
   ```env
   LANGCHAIN_API_KEY="your_langsmith_api_key_here"
   LANGCHAIN_TRACING_V2="true"
   LANGCHAIN_PROJECT="Q&A Chatbot Project"
   ```

---

## 🏃 Running the Chatbots

Make sure your virtual environment is active before running the commands.

### Run OpenAI Chatbot
```bash
streamlit run "2-OpenAI Chatbot/app.py"
```
Provide your OpenAI API key in the sidebar, select a model, type a question, and get a response.

### Run Ollama Chatbot
1. Ensure your local Ollama service is running.
2. Launch the Streamlit app:
   ```bash
   streamlit run "3-Ollama Chatbot/app.py"
   ```
3. Ask questions locally!

---

## 🎨 Screenshots / Architecture

The system flows and design processes are visualized below:

### 1. OpenAI Chatbot Flow Architecture (`Plan1.png`)
Shows the pipeline of the OpenAI-based chatbot model. It outlines how user prompts pass through LangChain's prompt templates, interact with the OpenAI API via `ChatOpenAI`, and format responses with output parsers.

![OpenAI Chatbot Architecture](Plan1.png)

### 2. Ollama Chatbot Flow Architecture (`Plan2.png`)
Illustrates the offline pipeline utilizing local execution. The prompt is processed through LangChain components and passed directly to the local Ollama instance running the `mistral` model.

![Ollama Chatbot Architecture](Plan2.png)

---

## 🔮 Future Improvements

- **Additional Models**: Support for more local models like Llama 3, Phi-3, and Gemma.
- **RAG (Retrieval-Augmented Generation)**: Implement document querying (PDF/TXT uploads) using vector stores (e.g., ChromaDB).
- **Session History**: Add chat memory to support continuous, multi-turn conversations.
- **Enhanced UI**: Customize styling, add dark/light mode toggles, and chat bubbles for user vs. assistant responses.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:
1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` or [MIT License](https://opensource.org/licenses/MIT) for more details.
