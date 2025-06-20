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

## AI Summarization

### MVP Scope
**Functionality:**
* Generate AI summaries with fixed length (~3 paragraphs)
* Consistent summary format for all users
* Simple, streamlined user experience

**Requirements:**
* API integration with selected LLM provider
* Single optimized prompt for medium-length summaries
* Text output formatting
* Store generated summaries for download

### Post-MVP Features (Future)
* Multiple summary length options (Short, Medium, Long)
* Custom summary styles or formats
* Summary customization preferences

---

#### Simple Web Interface

**Functionality:**
- **Upload Page:** Upload PDF + select summary length
- **Summary Display Page:** View + download summary

**Requirements:**
- Responsive and user-friendly design
- Basic error handling and status messages

---

## Basic Authentication

### MVP Scope
**Functionality:**
* Simple email + password registration and login
* User logout functionality
* Isolate user data (each user sees only their own files/summaries)

**MVP Requirements:**
* Email + password only (minimum 8 characters)
* No email verification required
* No password reset functionality 
* No user profile management
* Basic session management (24-hour timeout)

**Requirements:**
* Password hashing and input validation
* Session-based authentication
* Auth-required endpoints for file access

### Post-MVP Features (Future)
* Email verification
* Password reset functionality
* Social media logins
* User profile management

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
## Error Handling & User Experience

### Upload Errors
- **File too large (>10MB):** Display clear message "File size exceeds 10MB limit. Please select a smaller PDF file."
- **Wrong file type:** Show "Only PDF files are supported. Please select a .pdf file."
- **Upload failure:** Display retry option with "Upload failed. Please try again." message

### Processing Errors
- **PDF text extraction fails:** Show "Unable to extract text from this PDF. Please ensure it's a text-based PDF document."
- **Empty/unreadable PDF:** Provide guidance "This PDF appears to be empty or unreadable. Please try a different PDF file."
- **AI summarization fails:** Show retry option with "Summary generation failed. Please try again." button

### User Feedback During Processing
- Show progress indicator during file upload
- Display "Generating summary..." message with estimated time remaining
- Provide status updates for processes taking longer than expected

### Authentication Errors
- **Invalid login:** Clear error message "Invalid email or password. Please try again."
- **Session expired:** Redirect to login with explanation "Your session has expired. Please log in again."

### General Requirements
- All error messages must be user-friendly with no technical jargon
- Users should always have a clear next action available
- Critical errors should include contact/support information
- Provide helpful suggestions when possible (e.g., "Try a different PDF file")
---
## Assumptions

- All PDFs are in English and text-based.
- MVP supports only basic UI without mobile-first optimizations.
- No multi-user collaboration or team features.
