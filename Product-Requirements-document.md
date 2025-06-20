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

### Post-MVP Features (Future)
* Larger file size limits (up to 10MB+)
* Advanced PDF validation
* Support for password-protected PDFs

---

## Text Extraction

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
4. **Feedback buttons appear: "Was this summary helpful?" (Yes/No)**
5. **Optional comment box shows if user clicks "No" or wants to add suggestions**
6. Download option becomes available with generated summary

**Requirements:**
* Responsive design for desktop and mobile
* Progress indicators for upload and processing
* Basic error handling with inline messages
* No page navigation or routing needed
* Feedback collection interface after summary generation
* Simple "Was this helpful?" Yes/No buttons below each summary
* Optional comment text box for user suggestions
* Basic user analytics tracking for return visits

### Post-MVP Features (Future)
* Multi-page interface with dedicated summary pages
* User dashboard with file history
* Advanced UI components and animations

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

### Post-MVP Improvements (Future)
* Optimize to < 10 seconds summarization
* 99% uptime with robust infrastructure
* Concurrent request processing
* Advanced performance monitoring
---
## Data Management & Retention
  - User uploaded PDFs will be automatically deleted after 30 days
  - Generated summaries will be retained for 90 days or until user deletion
  - All user data must be permanently deleted within 7 days of account deletion
  - User feedback responses stored for product improvement analysis
  - Anonymous usage analytics (login frequency, feature usage) retained for 1 year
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
- Show progress indicator during file upload
- Display "Generating summary..." message with estimated time remaining
- Provide status updates for processes taking longer than expected

### Authentication Errors
- **Invalid login:** Clear error message "Invalid email or password. Please try again."
- **Session expired:** Redirect to login with explanation "Your session has expired. Please log in again."

### Usage Limit Errors
- **Daily/monthly limit reached:** "You've reached your summary limit for today. Please try again tomorrow or contact support for higher limits."

### General Requirements
- All error messages must be user-friendly with no technical jargon
- Users should always have a clear next action available
- Critical errors should include contact/support information
- Provide helpful suggestions when possible (e.g., "Try a different PDF file")
---
## Assumptions

- All PDFs are in English language only and text-based.
- MVP supports only basic UI without mobile-first optimizations.
- No multi-user collaboration or team features.
- Users will have reasonable usage patterns (not excessive daily uploads)
- API costs will remain within projected ranges during MVP testing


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
* Simple feedback collection: "Was this summary helpful?" (Yes/No)
* Optional comment box for improvement suggestions
* Track user return rate (do they use it again?)

### Key Questions to Validate
* Do users find the AI summaries useful and accurate?
* What's the main drop-off point in the user workflow?
* Do users complete the entire process or abandon midway?
* What feedback do users provide for improvements?

### Success Decision Criteria
* If 60%+ of users rate summaries as "helpful" → continue to v2
* If completion rate >70% → core workflow is solid
* If users return within 7 days → product has retention potential

### Data Collection (Simple)
* Basic analytics on user flow completion
* Feedback buttons on summary results
* Simple error tracking and logging