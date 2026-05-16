# ⚖️ DriveLegal: Location-Aware Traffic Law & Fine Intelligence

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30%2B-FF4B4B)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-green)
![Gemini](https://img.shields.io/badge/Google-Gemini_Flash-orange)

**DriveLegal** is a futuristic, highly performant web application powered by Agentic AI that helps users instantly understand local traffic laws, fines, and regulations anywhere in the world. 

Instead of scouring through dense municipal codes or generic search engine results, users can simply select their exact global location (Country ➡️ State ➡️ City) and choose a common legal query (e.g., "What are the speeding fines?"). The AI acts as a paralegal: it scrapes real-time local data and strictly formats the response into an easy-to-read legal brief.

---

## ✨ Features

- **🌍 Global Location Intelligence:** Uses the `country_state_city` database to provide an accurate, hierarchical dropdown of every country, state, and city in the world, ensuring the AI receives precise jurisdictional context.
- **⚡ High-Performance Caching:** Utilizes Streamlit's `@st.cache_data` to ensure the massive global location database loads instantly in the background without blocking the UI.
- **🤖 Agentic AI Pipeline (LangGraph):** Built on a state-based LangGraph architecture that autonomously queries the web using DuckDuckGo to pull real-time, highly localized municipal code data.
- **🛡️ Strict Output Enforcement:** Prompt engineering is completely decoupled from code into a `prompts.yaml` file, forcing the Gemini Flash AI to cut out "conversational filler" and output a strict format: `Quick Summary`, `The Law`, and `Penalties & Fines`.
- **🎨 Futuristic UI:** Custom glassmorphism CSS, glowing radial gradients, and dynamic premium components engineered on top of Streamlit.

---

## 🧠 How It Works (Architecture & Workflow)

The project separates the backend AI logic from the frontend UI. 

1. **User Input (`streamlit_app.py`):** The user selects their exact location and a query. 
2. **State Machine (`app.py`):** The query is injected into the LangGraph state machine.
3. **Real-Time Data Retrieval:** A DuckDuckGo search agent scrapes the web for the most recent traffic laws specific to that exact jurisdiction.
4. **AI Processing:** Google's `gemini-3-flash` model parses the raw web data.
5. **Prompt Enforcement (`prompts.yaml`):** The AI is strictly instructed to format the data into markdown, stripping away hallucinations and conversational filler.
6. **Delivery:** The formatted data is injected back into the frontend's glassmorphism UI card.

---

## 🚀 Setup & Installation

Follow these steps to run DriveLegal locally on your machine.

### 1. Clone the Repository
```bash
git clone https://github.com/SriHarsha25112006/DriveLegal.git
cd DriveLegal
```

### 2. Install Dependencies
Ensure you have Python 3.10+ installed. Install the required packages:
```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables
Create a `.env` file in the root directory and add your Google Gemini API key:
```env
GOOGLE_API_KEY="your_google_api_key_here"
```

### 4. Launch the Application
Run the application using the entry-point script:
```bash
python run.py
```
This will automatically spin up the Streamlit server and launch the futuristic UI in your default web browser!

---

## 📁 Project Structure

- `app.py`: The core backend logic containing the LangGraph state machine and Gemini integration.
- `streamlit_app.py`: The main frontend controller handling the UI, dynamic location dropdowns, and CSS injection.
- `prompts.yaml`: Centralized configuration file dictating the AI's strict output format and system instructions.
- `run.py`: Convenient execution script that bridges the environment and launches Streamlit.
- `requirements.txt`: Project dependencies.

---

> *Disclaimer: This tool utilizes AI and web scraping to aggregate information. It is designed for educational and informational purposes and does not constitute formal legal advice.*
