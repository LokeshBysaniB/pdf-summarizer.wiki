# Product Requirements Document (PRD)

## Project: AI-Powered PDF Summarizer MVP  
**Date:** June 19, 2025  
**Owner:** [Your Name or Team]

---

## 1. Overview

This MVP enables users to upload PDF documents, extract text content, and receive concise AI-generated summaries. The platform offers secure file storage, user authentication, and a simple web interface.

---

## 2. Objectives

- Allow users to upload and securely store PDF files.
- Extract text from uploaded PDFs (text-based only).
- Generate AI-powered summaries (short, medium, long).
- Provide a downloadable summary file.
- Support basic authentication and user-level file access.

---

## 3. Core Features

### 3.1 PDF Upload & Storage

**Functionality:**
- Users can upload PDF files (up to 10MB).
- PDFs are validated for type and size.
- PDFs are stored securely in **AWS S3**, organized per user.

**Requirements:**
- File type: `.pdf` only
- Max file size: 10MB
- S3 bucket with appropriate access policies
- Optional: Virus scanning (future enhancement)

---

### 3.2 Text Extraction

**Functionality:**
- Extract text from uploaded PDFs (text-based only).
- Skip scanned/image-based PDFs (no OCR in MVP).

**Requirements:**
- Use **Python** libraries like `PyPDF2` or `pdfplumber`
- Handle edge cases (e.g., empty pages, malformed PDFs)

---

### 3.3 AI Summarization

**Functionality:**
- Generate AI summaries via **OpenAI API** or **AWS Bedrock**.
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

### 3.4 Simple Web Interface

**Functionality:**
- **Upload Page:** Upload PDF + select summary length
- **Summary Display Page:** View + download summary

**Requirements:**
- Framework suggestion: **React** or **Vue.js**
- Responsive and user-friendly design
- Basic error handling and status messages

---

### 3.5 Basic Authentication

**Functionality:**
- User sign-up, login, logout
- Secure file and summary access per user

**Requirements:**
- Use **Amazon Cognito** or basic session-based auth in Python backend
- Password hashing, input validation
- Auth tokens or sessions

---

## 4. Non-Functional Requirements

- **Performance:** Summarization response time < 10 seconds
- **Security:**  
  - Use HTTPS  
  - Secure storage (S3 encryption at rest and in transit)  
  - Auth-required endpoints
- **Scalability:** Designed to support 100+ users initially
- **Availability:** 99% uptime expected

---

## 5. Tech Stack

| Component            | Technology                        |
|----------------------|------------------------------------|
| Frontend             | React / Vue.js (TBD)               |
| Backend              | Python (Flask / FastAPI)           |
| AI Integration       | OpenAI API / AWS Bedrock           |
| File Storage         | AWS S3                             |
| Authentication       | Amazon Cognito / Custom Auth       |
| Deployment           | AWS EC2 / AWS Lambda (TBD)         |
| Database (optional)  | AWS DynamoDB / PostgreSQL (TBD)    |



---

## 6. Assumptions

- All PDFs are in English and text-based.
- MVP supports only basic UI without mobile-first optimizations.
- No multi-user collaboration or team features.
