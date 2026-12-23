# 📋 Internship Application Multi-Agent System

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python&logoColor=white)
![python-docx](https://img.shields.io/badge/Parsing-python--docx-2B579A)
![PyPDF2](https://img.shields.io/badge/Parsing-PyPDF2-E34F26)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent-8E75B2)

A Python prototype where **three cooperating agents**, coordinated by an orchestrator,
check an internship application document for missing information and generate a clear
notification message for the student.

**This is a rule-based prototype. No LLM or external API is used.**

## ✨ Features

- Reads application documents in `.txt`, `.docx`, and `.pdf` formats.
- Checks six required items: student name, student ID, department, CV, internship form, and student signature.
- Detects fields that are present but left empty (for example `Student Signature:` with no value).
- Returns a structured `SUCCESS` or `ERROR` result with found and missing items.
- Generates a student-facing message that lists exactly what needs to be fixed.
- Saves every step (extracted text, validation result, notification, workflow log) for traceability.

## 🚀 Setup and run

Use **Python 3.11**. From the project folder in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

When prompted, enter the path to an application file. You can try the included sample:

```text
Enter internship application file path: sample_application.txt
```

## 🤖 How it works

The orchestrator passes the document through each agent in order:

**Document Loader → IDP Agent → Knowledge-Based Conversational AI Agent**

1. **Document Loader** extracts text from the uploaded TXT, DOCX, or PDF file.
2. **IDP Agent** (Intelligent Document Processing) searches the text for each required item
   and checks that it has a value. It returns a structured result with the status,
   found items, missing items, and a reasoning log.
3. **Knowledge-Based Conversational AI Agent** turns the IDP result into a clear message
   for the student, listing any missing items in readable form.

Each agent returns structured data with the next step, so the orchestrator stays simple
and every agent can be tested or replaced on its own.

Results are saved to `projects/Internship_Application_System/`:

| File | Content |
|---|---|
| `extracted_document_text.txt` | Raw text extracted from the document |
| `idp_result.json` | Validation status, found and missing items |
| `student_notification.json` | Generated student message |
| `workflow_log.txt` | Step-by-step log of the agent workflow |

## 📁 Project structure

```text
internship_multi_agent/
├── main.py                     # Entry point (asks for the file path)
├── orchestrator.py             # Coordinates the agents and saves results
├── document_loader.py          # Text extraction for TXT, DOCX, and PDF
├── idp_agent.py                # Checks required items and missing values
├── conversational_ai_agent.py  # Generates the student notification
├── sample_application.txt      # Example input with sample data
├── requirements.txt
└── .gitignore
```

## 🔮 Possible improvements

- Replace keyword matching with an LLM and structured outputs for more flexible document understanding.
- Add OCR support for scanned PDFs.
- Add unit tests for each agent.
