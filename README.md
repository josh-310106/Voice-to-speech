# Voice → Ticket Agent (POC)

A Streamlit-based Proof of Concept (POC) application that automatically transcribes voice support calls using Whisper speech-to-text, analyzes call context using an LLM, and formats+stores tickets in an SQLite database. 

It generates ticket metadata including Title, Description, Category, and Priority, along with advanced AI characteristics like Sentiment Analysis, Emotion Detection, Support Team Assignment, Ticket Summary, and Suggested Troubleshooting Resolutions.

---

## Folder Structure

```
voice_ticket_agent/
├── .env.template             # Template environment configurations
├── .env                      # Local environment configurations (contains API keys)
├── requirements.txt          # Python dependencies
├── config.py                 # Configuration loader module
├── database.py               # SQLite database setup and query module
├── transcription.py          # Whisper transcription wrapper (supports Live and Mock modes)
├── ticket_extractor.py       # OpenAI LLM extraction and enhancement engine
└── app.py                    # Streamlit web application dashboard entrypoint
```

---

## Setup Instructions

### 1. Prerequisites
- Python 3.8 or higher installed on your system.
- An OpenAI API Key (optional: needed only for live transcriptions/analyses).

### 2. Installation
Clone or navigate to the project directory and install the required dependencies:
```bash
pip install -r requirements.txt
```

### 3. Environment Configuration
By default, a `.env` file is pre-created with `USE_MOCK_SERVICES=True`. 
This allows testing the entire application and page flows without requiring an OpenAI API Key.

To enable **Live OpenAI API Mode**:
1. Open `.env` in a text editor.
2. Input your OpenAI API key:
   ```env
   OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxxxxxxxxxx
   USE_MOCK_SERVICES=False
   ```

### 4. Run the Application
Start the Streamlit dashboard:
```bash
streamlit run app.py
```
This will start the local server and open the web dashboard in your browser (typically at `http://localhost:8501`).

---

## Sample Test Audio Workflow

To test the system without record-ready support audio, you can upload any small MP3 or WAV file. The application's **Mock Service** matches key words in the **uploaded filename** to simulate standard customer service scenarios.

### Mock Scenarios Keyword Reference:
Rename any test audio file on your computer to match one of the scenarios below to check classification behavior:

1. **Hardware Outage (Critical Priority)**:
   - **Trigger Filename Keywords**: `hardware`, `hard`, `drive`, `disk`, `usb`, `screen`
   - **Expected Output**: Classifies category as **Hardware**, priority as **Critical**, emotion as **Frustrated**, team assigned to **Hardware Support**, and drafts a hard drive backup recovery ticket.

2. **Account Lockout (High Priority)**:
   - **Trigger Filename Keywords**: `login`, `password`, `lock`, `auth`, `signin`
   - **Expected Output**: Classifies category as **Authentication**, priority as **High**, emotion as **Anxious**, team assigned to **Access & IAM Team**, and drafts a password reset ticket.

3. **Double Billing Charge (Medium Priority)**:
   - **Trigger Filename Keywords**: `billing`, `payment`, `charge`, `card`, `refund`, `price`
   - **Expected Output**: Classifies category as **Billing**, priority as **Medium**, emotion as **Angry**, team assigned to **Billing & Accounts**, and drafts a subscription refund ticket.

4. **PDF Exporter Crash (Critical Priority)**:
   - **Trigger Filename Keywords**: `crash`, `freeze`, `bug`, `error`, `segfault`, `software`
   - **Expected Output**: Classifies category as **Software**, priority as **Critical**, emotion as **Frustrated**, team assigned to **Software Engineering**, and drafts a segfault exception ticket.

5. **General Support Inquiry (Medium Priority)**:
   - **Trigger Filename Keywords**: Any other filename (e.g. `test.mp3`)
   - **Expected Output**: Classifies category as **Software**, priority as **Medium**, emotion as **Calm**, team assigned to **General Helpdesk**, and drafts a workspace notification change request ticket.

---

## SQLite Database Verification

All tickets are written to a local database named `tickets.db`.
You can verify the database tables using any SQLite viewer or directly from Python:
```python
import sqlite3
conn = sqlite3.connect("tickets.db")
cursor = conn.cursor()
cursor.execute("SELECT ticket_number, title, category, priority FROM tickets")
for row in cursor.fetchall():
    print(row)
```
