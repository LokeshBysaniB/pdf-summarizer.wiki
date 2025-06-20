# Product Requirements Document (PRD)

## Project: AI-Powered PDF Summarizer MVP  
---

### 🎯 Goal

Build a web application where users can:
- Upload a PDF
- Extract its text
- Get an AI-generated summary 
- View and download the summary
- Secure access via user authentication

---

### Core Features

#### PDF Upload & Storage

**Functionality:**
- Users can upload PDF files (up to 10MB).
- PDFs are validated for type and size.
- PDFs are stored securely.

**Requirements:**
- File type: `.pdf` only
- Max file size: 10MB

---

#### Text Extraction

**Functionality:**
- Extract text from uploaded PDFs (text-based only).
- Skip scanned/image-based PDFs (no OCR in MVP).

**Requirements:**
- Handle edge cases (e.g., empty pages, malformed PDFs)

---

#### AI Summarization

**Functionality:**
- Generate AI summaries.
- Users can choose summary length:
  - **Short** (~1 paragraph)
  - **Medium** (~3 paragraphs)
  - **Long** (~1 page)

**Requirements:**
- API integration with selected LLM provider
- Prompt tuning for summary length
- Text output formatting
- Store generated summaries for download

---

#### Simple Web Interface

**Functionality:**
- **Upload Page:** Upload PDF + select summary length
- **Summary Display Page:** View + download summary

**Requirements:**
- Responsive and user-friendly design
- Basic error handling and status messages

---

#### Basic Authentication

**Functionality:**
- User sign-up, login, logout
- Secure file and summary access per user

**Requirements:**
- Password hashing, input validation
- Auth tokens or sessions

---

## Non-Functional Requirements

- **Performance:** Summarization response time < 10 seconds
- **Security:**  
  - Use HTTPS  
  - Secure storage  
  - Auth-required endpoints
- **Scalability:** Designed to support 100+ users initially
- **Availability:** 99% uptime expected

---
## Data Management & Retention
  - User uploaded PDFs will be automatically deleted after 30 days
  - Generated summaries will be retained for 90 days or until user deletion
  - All user data must be permanently deleted within 7 days of account deletion
---
## Assumptions

- All PDFs are in English and text-based.
- MVP supports only basic UI without mobile-first optimizations.
- No multi-user collaboration or team features.
