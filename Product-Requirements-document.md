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

## PDF Upload & Storage

### MVP Scope  
**Functionality:**
* Users can upload PDF files (up to 5MB, max 30 pages)
* Basic PDF validation for type and size
* PDFs stored securely per user

**MVP Requirements:**
* File type: `.pdf` only
* Max file size: 5MB
* Max pages: 30 pages
* Simple validation (extension + size check only)

**Requirements:**
* Secure file storage
* User-isolated file access

---

## Text Extraction

**Functionality:**
- Extract text from uploaded PDFs (text-based only)
- Skip scanned/image-based PDFs (no OCR in MVP)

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

---

## Simple Web Interface

### MVP Scope  
**Functionality:**
* Single-page application with streamlined workflow
* Upload area at top of page
* Summary displays below on same page after processing
* Download button appears with generated summary

**MVP User Flow:**
1. User sees PDF upload area
2. User selects and uploads PDF (with progress indicator)
3. Summary generates and appears below upload area
4. Download option becomes available with generated summary

**Requirements:**
* Responsive design for desktop and mobile
* Progress indicators for upload and processing (basic spinner/loading message)
* Basic error handling with inline messages
* No page navigation or routing needed

---

## Basic Authentication

### MVP Scope  
**Functionality:**
* Simple email + password registration and login
* User logout functionality
* Isolate user data (each user sees only their own files/summaries)
* Track user usage for cost management and limits

**MVP Requirements:**
* Email + password only (minimum 8 characters)
* No email verification required
* No password reset functionality  
* No user profile management
* Basic session-based login (no advanced timeout handling)

**Requirements:**
* Password hashing and input validation
* Session-based authentication
* Auth-required endpoints for file access

---

## Non-Functional Requirements

### MVP Scope  
* **Performance:**  
  * Summarization response time < 30 seconds  
  * File upload time < 5 seconds (for 5MB files)  
  * One request processed at a time per user  
* **Security:**  
  * Use HTTPS  
  * Secure file storage  
  * Authentication-required endpoints  
* **Scalability:** Support 50+ concurrent users initially  
* **Availability:** 95% uptime target  
* **Cost Management:** API usage monitoring and user limits to maintain sustainable costs  

### Success Criteria for MVP
* Users can successfully upload and get summaries
* Response times meet user expectations
* No critical security vulnerabilities

---

## Data Management & Retention

- User uploaded PDFs and summaries will be retained during MVP testing phase (manual cleanup by dev team as needed)
- No automated deletion or expiry policies enforced during MVP
- No user-facing data management features included
- No persistent analytics or user behavior tracking included

---

## Error Handling & User Experience

### Upload Errors
- **File too large (>5MB):** Display clear message "File size exceeds 5MB limit. Please select a smaller PDF file."
- **Wrong file type:** Show "Only PDF files are supported. Please select a .pdf file."
- **Upload failure:** Display retry option with "Upload failed. Please try again." message

### Processing Errors
- **PDF text extraction fails:** Show "Unable to extract text from this PDF. Please ensure it's a text-based PDF document."
- **Empty/unreadable PDF:** Provide guidance "This PDF appears to be empty or unreadable. Please try a different PDF file."
- **AI summarization fails:** Show retry option with "Summary generation failed. Please try again." button

### User Feedback During Processing
- Show basic spinner or "Processing…" message during file upload and summarization
- No estimated time required
- Provide status updates only if process takes longer than 30 seconds

### Authentication Errors
- **Invalid login:** Clear error message "Invalid email or password. Please try again."
- **Session expired or invalid:** Redirect to login with message "Please log in again to continue."

### Usage Limit Errors
- **Daily/monthly limit reached:** "You've reached your summary limit for today. Please try again tomorrow or contact support for higher limits."

### General Requirements
- All error messages must be user-friendly with no technical jargon
- Users should always have a clear next action available
- Critical errors should include contact/support information
- Provide helpful suggestions when possible (e.g., "Try a different PDF file")

---

## Assumptions

- All PDFs are in English language only and text-based
- MVP supports only basic UI (no advanced mobile-first optimization)
- No user feedback system is included
- No multi-user collaboration or team features
- Users will have reasonable usage patterns (not excessive daily uploads)
- API costs will remain within projected ranges during MVP testing

---

## MVP Success Metrics & Validation

### Success Criteria
**Usage Metrics:**
* 50+ unique users try the product in first month
* 70%+ completion rate (successful PDF → summary workflow)
* <5% technical error rate for PDF processing

### Cost Management (MVP)
* Monitor API usage costs - target <$200/month for first 100 users
* Set daily/monthly usage limits per user to control costs
* Track average cost per summary for pricing decisions

**User Validation:**
* Manual feedback collection via survey or interview post-MVP
* Track completion rate and manual user reactions
* No in-app feedback buttons or analytics tracking included

### Key Questions to Validate
* Do users find the AI summaries useful and accurate?
* What's the main drop-off point in the user workflow?
* Do users complete the entire process or abandon midway?

### Success Decision Criteria
* If 60%+ of users report summaries as helpful via manual feedback → continue to v2
* If completion rate >70% → core workflow is solid
* If a subset of users return manually or report interest → product has retention potential

### Data Collection (Simple)
* Basic server-side logs for completion tracking
* No persistent analytics platform integration in MVP
* Manual collection of user feedback post-use
