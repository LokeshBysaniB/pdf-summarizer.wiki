# 1. Overview

## 🧠 Purpose

We are building a **web application** that allows users to:
- Upload PDF files
- Extract their contents using **Amazon Textract**
- Summarize the text using **AWS Bedrock**
- Display and optionally download the summarized text
- Keep all data and access **secure and user-specific** using **Amazon Cognito**

## 🎯 Goals

- Use **AWS-native serverless services** to minimize infrastructure management
- Ensure the application is **scalable**, **secure**, and beginner-friendly to build
- Make each part modular, so it can be updated or replaced later

## 👥 Target Users

- Individual users who want to extract and summarize documents
- Must be able to log in securely, upload files, and retrieve results
# 2. System Architecture

---

## 2.1 Architecture Diagram Description

The system consists of three major layers:

### 1. Frontend (Client Layer)
- A **React** application hosted as a **static website on Amazon S3**
- Responsibilities:
  - User authentication (via Amazon Cognito)
  - PDF file upload
  - Summary length selection
  - Viewing and downloading the generated summary
  - Communicating with the backend through **API Gateway**

---

### 2. Backend (API + Business Logic Layer)
- **AWS Lambda functions (Python)** handle backend logic
- Exposed via **API Gateway** as REST API endpoints
- Interact with:
  - Amazon S3 (file storage)
  - Amazon Textract (text extraction)
  - AWS Bedrock (AI summarization)
  - Amazon Cognito (token validation)

---

### 3. Storage & Processing (Cloud Infrastructure Layer)
- **Amazon S3**: Stores PDFs, extracted text (optional), and summaries
- **Amazon Textract**: Extracts text from PDF files
- **AWS Bedrock**: Generates AI summaries
- **Amazon Cognito**: Manages user identity and authentication

---

## 2.2 Component Breakdown

| Component             | Technology / Service       | Description                                                                 |
|----------------------|----------------------------|-----------------------------------------------------------------------------|
| **Frontend**          | React + Amazon S3           | UI for login, upload, summary display/download                             |
| **Authentication**    | Amazon Cognito              | Secure user login/signup, token issuance                                   |
| **API Gateway**       | Amazon API Gateway          | REST API entry point from frontend                                         |
| **Backend Logic**     | AWS Lambda (Python + boto3) | Serverless functions for upload, extract, summarize, and download          |
| **Storage**           | Amazon S3                   | Private file storage (PDFs, summaries, etc.)                               |
| **Text Extraction**   | Amazon Textract             | Extracts text (OCR or embedded) from uploaded PDF                          |
| **Summarization**     | AWS Bedrock                 | Generates AI-based summaries from extracted text                           |

---

## 2.3 Data Flow Summary

### 1. User Login
- User accesses the React app
- Logs in or signs up via **Amazon Cognito**
- Receives a **JWT access token**

---

### 2. Upload PDF
- User selects a PDF and clicks "Upload"
- Frontend sends `POST /upload` with:
  - PDF file
  - JWT token
- **API Gateway → Lambda** (`upload_pdf`)
  - Validates file (PDF, <10MB)
  - Stores in **Amazon S3** under `user_id/filename.pdf`

---

### 3. Extract Text
- Frontend sends `POST /extract` with file info + token
- API Gateway → `extract_text` Lambda
  - Calls **Amazon Textract**
  - Extracts raw text from PDF
  - Optionally stores text in S3

---

### 4. Summarize Text
- Frontend (or backend) sends `POST /summarize` with text + summary length
- Lambda calls **AWS Bedrock** (e.g., Claude) with prompt
- Receives summary
- Stores summary as `.txt` in S3 (`user_id/summary.txt`)

---

### 5. View & Download Summary
- User sends `GET /summary` or `GET /download`
- Lambda fetches summary from S3
- Returns summary to frontend for display/download

---

### 6. Security (Applies Throughout)
- Every request includes **Cognito JWT token**
- API Gateway validates token using **Cognito authorizer**
- Lambda functions:
  - Authorize user
  - Access only that user's S3 folder
