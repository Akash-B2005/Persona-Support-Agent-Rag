**Persona Support Agent (RAG-Based AI Assistant)**

Project Description

Persona Support Agent is an AI-powered customer support assistant designed to provide personalized and context-aware responses to user queries. The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from a knowledge base and generate accurate answers using Gemini AI. It also supports intent classification and escalation of complex queries to human agents when required.

Features

🤖 AI-powered customer support assistant

🔍 Retrieval-Augmented Generation (RAG) for contextual responses

🧠 Intent classification for understanding user queries

📚 Knowledge base retrieval using ChromaDB

⚡ Fast and personalized response generation

🚨 Escalation mechanism for complex support cases

🔒 Secure environment variable management

🧪 Automated testing for classifier, generator, and escalator modules


Technologies Used

Python – Core programming language

Gemini AI – Large Language Model for response generation

ChromaDB – Vector database for document retrieval

RAG (Retrieval-Augmented Generation) – Context-aware AI responses

VS Code – Development environment

Git & GitHub – Version control and project hosting


Project Structure

persona-support-agent/
│
├── src/
├── data/
├── chroma.db/
├── app.py
├── requirements.txt
├── test_classifier.py
├── test_generator.py
├── test_escalator.py
└── README.md

Installation Steps

1. Clone the Repository

git clone https://github.com/Akash-B2005/Persona-Support-Agent-Rag.git
cd Persona-Support-Agent-Rag

2. Create a Virtual Environment

python -m venv venv

3. Activate Virtual Environment

Windows:

venv\Scripts\activate

Linux/Mac:

source venv/bin/activate

4. Install Dependencies

pip install -r requirements.txt

5. Configure Environment Variables

Create a .env file and add:

GEMINI_API_KEY=your_api_key

6. Run the Application

streamlit run app.py

Screenshots
Application Interface

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c3f204bb-5b1a-4d80-9bae-e18b22eaa57a" />

Future Enhancements
Multi-language support
Voice-based interaction
Advanced analytics dashboard
Integration with CRM platforms
Real-time chat support

Author
Akash B
