# 🔎 LangChain Chat with Search

An AI-powered **Search Assistant** built with **LangChain**, **Groq**, and **Streamlit** that intelligently answers questions by combining information from multiple trusted sources.

The application uses a **LangChain Agent** to dynamically choose the most appropriate tool for each query, delivering accurate, context-aware, and research-backed responses in a simple chat interface.

### 🔍 Supported Search Sources

- 🌐 DuckDuckGo Web Search
- 📚 Wikipedia
- 📄 arXiv Research Papers

---

# 🚀 Live Demo

**🌐 Live Application:** *(Coming Soon)*

> Add your Streamlit deployment link here.

```text
https://your-streamlit-app.streamlit.app
```

---

# 📸 Project Screenshots

## 🏠 Home Page

A clean and interactive interface where users can enter their Groq API key and ask questions.

![Home Page](photos/home_page.png)

---

## ⚙️ Agent Reasoning

The LangChain Agent automatically selects the most relevant tool, reasons through the query, and streams its thought process while generating the answer.

![Agent Working](photos/WhileWorkingResponse.png)

---

## 💬 Final Response

The assistant combines information from multiple sources to provide a comprehensive and accurate response.

![Final Response](photos/response.png)

---

# ✨ Features

- 🤖 Intelligent LangChain Agent
- 🌐 Real-time Web Search with DuckDuckGo
- 📚 Wikipedia Knowledge Retrieval
- 📄 arXiv Research Paper Search
- ⚡ Fast LLM inference using **Groq (Llama 3.1 8B Instant)**
- 💭 Live Agent Reasoning Display
- 🎨 Interactive Streamlit Chat Interface
- 🔐 Secure Groq API Key Input
- 🔄 Automatic Tool Selection Based on User Queries

---

# 🛠️ Tech Stack

- **Python**
- **Streamlit**
- **LangChain**
- **LangChain Community**
- **LangChain Groq**
- **Groq API**
- **DuckDuckGo Search**
- **Wikipedia API**
- **arXiv API**
- **python-dotenv**

---

# 📂 Project Structure

```text
langchain-chat-with-search/
│
├── photos/
│   ├── home_page.png
│   ├── WhileWorkingResponse.png
│   └── response.png
│
├── app.py
├── requirements.txt
├── .gitignore
├── .env
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/amnsingh05/langchain-chat-with-search.git
cd langchain-chat-with-search
```

---

## 2️⃣ Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Run the Application

```bash
streamlit run app.py
```

---

# 🔑 Groq API Key

This project requires a **Groq API Key**.

Create a free API key from:

**https://console.groq.com/keys**

After launching the application, paste your API key into the sidebar to start chatting.

---

# 💡 Example Questions

- What is Machine Learning?
- Explain Retrieval-Augmented Generation (RAG).
- What are AI Agents?
- Who is Geoffrey Hinton?
- Explain Quantum Computing in simple terms.
- Find a research paper on Vision Transformers.
- What is LangChain, and why is it used?
- Summarize the latest research on Large Language Models.
- Compare CNNs and Transformers.
- Explain Reinforcement Learning with examples.

---

# 📦 Requirements

Main libraries used in this project:

- streamlit
- langchain
- langchain-community
- langchain-groq
- duckduckgo-search
- wikipedia
- arxiv
- python-dotenv

---

# 🌟 Future Improvements

- 🧠 Conversation Memory
- 💬 Chat History
- 📄 PDF Export
- 🔗 Source Citations with Links
- 🤖 Multiple LLM Support
- 🎙️ Voice Input
- 📁 File Upload Support
- 🔍 Additional Search Providers
- 📥 Export Chat as PDF/Markdown

---

# 🤝 Contributing

Contributions, issues, and feature requests are welcome!

If you'd like to contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

# 📬 Connect With Me

### 💻 GitHub

**Profile:**  
https://github.com/amnsingh05

**Repository:**  
https://github.com/amnsingh05/langchain-chat-with-search

### 💼 LinkedIn

https://www.linkedin.com/in/amnsingh0

---

# ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub.

Your support helps others discover the project and motivates me to continue building open-source AI applications.

---

<div align="center">

### ❤️ Built with LangChain, Groq & Streamlit

If you like this project, don't forget to ⭐ the repository!

</div>