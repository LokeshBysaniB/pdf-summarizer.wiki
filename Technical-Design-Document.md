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
