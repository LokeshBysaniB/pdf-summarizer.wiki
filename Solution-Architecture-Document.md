## Project: AI-Powered PDF Summarizer (Serverless, AWS-based)
---

## 1. System Overview

This system is a secure, serverless web application that allows users to:
- Upload PDF files
- Extract text from the PDFs
- Generate AI-based summaries
- View and download those summaries
- Authenticate securely with email/password

The entire solution is built using **AWS-native services**, leveraging a fully serverless architecture. It ensures data security, isolation per user, and fast, cost-efficient AI processing. The solution is designed for enterprise-grade compliance, scalability, and learning-focused implementation.

### 🎯 Primary Goals
- Use only AWS services from within your company's account
- Avoid any external AI services (no OpenAI, no third-party APIs)
- Demonstrate end-to-end Lambda orchestration using best practices
- Focus on security, modularity, and real-world applicability

---
---

## 2. Component Breakdown

| Component | Description | AWS Service(s) Used |
|----------|-------------|---------------------|
| **Frontend** | Web interface to upload PDFs, view summaries, and download results. Built as a single-page app. | static hosting in S3  |
| **Authentication Service** | Handles user sign-up, login, and session management. Ensures users only access their own data. | Amazon Cognito  |
| **File Upload & Storage** | Uploads and stores PDFs in secure, user-specific locations. | API Gateway → Lambda → Amazon S3 |
| **Text Extraction Service** | Extracts text content from uploaded PDFs (non-scanned only). Skips image-based PDFs. | Lambda reading from S3 |
| **AI Summarization Service** | Generates a ~3-paragraph summary from extracted text using a fixed prompt. | Lambda + Amazon Bedrock *(or SageMaker, or stub during MVP)* |
| **Summary Display & Download** | Displays the summary in the UI and allows downloading as `.txt` or `.pdf`. | Frontend + signed S3 URLs |
| **Error Handling & Logging** | Handles validation, retry, and errors. Logs are stored centrally for debugging. | CloudWatch Logs *(optional: SNS for alerts)* |

---

## 3. AWS Services Used

Below is a list of AWS services used in this solution, along with their roles and purpose:

| Service | Purpose |
|--------|---------|
| **Amazon S3** | Stores uploaded PDF files and generated summaries. Used with signed URLs for secure access. |
| **AWS Lambda** | Serverless compute for handling file validation, PDF text extraction, AI summarization, and signed URL generation. |
| **Amazon API Gateway** | Exposes secure HTTPS endpoints to trigger Lambda functions from the frontend. |
| **Amazon Cognito**  | Manages user authentication (sign-up, sign-in, session tokens). Controls access to user-specific files. |
| **Amazon Bedrock**  | Generates AI summaries from extracted PDF text using foundation models like Claude, Titan, or Mistral. |
| **Amazon CloudWatch** | Stores logs for debugging and monitoring Lambda execution and failures. |
| **AWS IAM** | Defines fine-grained permissions for secure interactions between services (e.g., Lambda → S3, API Gateway → Lambda). |

---

## 4. Security & Authentication Model

The system uses **user-level authentication and data isolation** to ensure that users can only access their own PDFs and summaries. It also uses AWS-native security features to protect sensitive data in transit and at rest.

### 4.1 User Authentication

| Mechanism | Description |
|-----------|-------------|
| **Amazon Cognito** | Handles user sign-up, login, and session management using email + password. |
| **JWT Tokens** | After login, Cognito provides a token to the frontend. This token is sent in API requests for authentication. |
| **Token Validation** | API Gateway validates the JWT token using an authorizer before invoking the backend Lambda functions. |

---

### 4.2 Access Control

| Data Type | Access Strategy |
|-----------|-----------------|
| **User PDFs** | Stored in Amazon S3 under a user-specific prefix (e.g., `user123/uploads/`). IAM policies or Lambda logic ensure users can only access their own files. |
| **Summaries** | Stored similarly under a secure path (`user123/summaries/`). Accessed only via signed URLs. |
| **APIs** | All protected endpoints require valid authentication token. Unauthorized requests are rejected. |

---

### 4.3 Data Protection

| Protection Area | Strategy |
|------------------|----------|
| **In Transit** | All communication happens over HTTPS (API Gateway enforces it). |
| **At Rest** | All files in S3 are encrypted using SSE-S3 (Server-Side Encryption by AWS). |
| **Logs & Events** | Logs go to CloudWatch. Sensitive data (e.g., full text) is not logged. Optional alerts via SNS can be added. |

---

### 4.4 IAM Role Best Practices

- Each Lambda function gets the **minimum IAM permissions** needed:
  - Read-only for S3 input bucket
  - Write-only for S3 output bucket
  - Bedrock access for summarization Lambda
- API Gateway invokes only authorized Lambda functions
- Cognito access is scoped to specific app clients only

---

## 6. Error Handling & Retry Strategy

A reliable system must handle failures gracefully. This architecture includes both **frontend feedback** and **backend fail-safes** to ensure usability even when something goes wrong.

---

### 6.1 Upload & Validation Errors

| Scenario | Handling |
|----------|----------|
| **File too large (>5MB)** | Frontend validation with message: “File size exceeds 5MB limit.” |
| **Wrong file type** | Frontend validation + Lambda check. Message: “Only .pdf files are supported.” |
| **Upload failure (network issue, timeout)** | Retry button in UI + retry logic on frontend |

---

### 6.2 PDF Processing Errors

| Scenario | Handling |
|----------|----------|
| **Unreadable PDF (empty, scanned)** | Lambda returns error → frontend shows: “Text extraction failed. Please use a text-based PDF.” |
| **Malformed PDF** | Catch and log in Lambda. Message: “Invalid or corrupt PDF.” |
| **No extractable text** | Custom message: “This file does not appear to contain readable text.” |

---

### 6.3 AI Summarization Failures

| Scenario | Handling |
|----------|----------|
| **Model timeout / API error** | Retry in Lambda (1–2 times max). Frontend shows: “Summary generation failed. Please try again.” |
| **Empty or bad output** | Fallback message: “Unable to generate a summary for this content.” |
| **Text too long for model** | Pre-check in Lambda (chunk or truncate if needed) |

---

### 6.4 Authentication & Access Errors

| Scenario | Handling |
|----------|----------|
| **Invalid login credentials** | Cognito handles + frontend message: “Invalid email or password.” |
| **Expired session token** | API Gateway blocks request → frontend redirects to login with: “Session expired. Please log in again.” |
| **Unauthorized access to file** | S3 or Lambda enforces access restrictions; error logged, message shown: “Access denied.” |

---

### 6.5 Retry & Logging Strategy

| Layer | Strategy |
|-------|----------|
| **Lambda functions** | Use `try/catch` blocks. Controlled retry (1–2 attempts max). Errors logged in CloudWatch. |
| **Frontend** | Retry on upload failure, summarization failure. Simple exponential backoff logic if needed. |
| **Monitoring** | All Lambda errors are logged. Optional: setup CloudWatch Alarms or SNS alerts. |

---

### 6.6 User Experience Principles

- Avoid exposing technical errors (e.g., stack traces)
- Every error message includes **a clear next step** (retry, try another file, login again)
- If something fails silently, always **log it** and optionally notify the team during MVP phase

---

## 8. Cost & Performance Considerations

The architecture is designed to balance **low cost**, **fast performance**, and **reasonable scalability** using AWS serverless services.

---

### 8.1 Performance Targets (MVP)

| Task | Target |
|------|--------|
| **PDF Upload Time** | < 5 seconds (up to 5MB) |
| **Text Extraction** | < 3 seconds per file |
| **Summary Generation** | < 30 seconds (API call + formatting) |
| **End-to-End Flow** | < 45 seconds from upload to summary |
| **Concurrency** | Support 50+ active users with isolated workflows |

---

### 8.2 AWS Service Costs (Estimates)

| Service | Free Tier? | Cost Risk | Notes |
|--------|------------|-----------|-------|
| **Lambda** | ✅ Yes (1M free invocations/month) | Low | Costs scale with execution time and memory |
| **API Gateway** | ✅ Yes | Low | Up to 1M HTTP requests/month in free tier |
| **S3** | ✅ Yes | Low | First 5 GB/month free; PDFs + summaries will be small |
| **Cognito** | ✅ Yes | Low | 50,000 monthly active users free |
| **CloudWatch Logs** | ✅ Yes | Low | Watch log volume; set retention rules |
| **Amazon Bedrock** | ❌ No free tier | Medium–High | Cost per request depending on model (e.g., Claude, Titan) |

> ☑️ Tip: Use **mock summaries** during testing to avoid unnecessary Bedrock charges.

---

### 8.3 Cost Optimization Strategies

- ✅ Add **daily/monthly limits per user** (e.g., 5 summaries/day)
- ✅ Use **Bedrock runtime filtering** to avoid unnecessary calls
- ✅ Store **summaries for reuse** — don’t reprocess if already available
- ✅ Use **batch processing** if future workload increases
- ✅ Set **CloudWatch retention** to avoid bloated logs

---

### 8.4 Scaling Strategy (Post-MVP)

| Resource | Scaling Method |
|----------|----------------|
| **Lambdas** | Auto-scaled based on invocation |
| **S3** | Infinitely scalable for files and summaries |
| **Bedrock** | Serverless scaling — pay per use |
| **Auth** | Cognito scales automatically |
| **API Limits** | Throttle based on IP/token using API Gateway usage plans |

---

### 8.5 Monitoring and Alerts (Optional for MVP)

- **CloudWatch Alarms** on:
  - Lambda errors
  - Bedrock usage
  - API throttling
- **Billing alerts**: Set up with AWS Budgets to track total usage (e.g., alert at $50)


