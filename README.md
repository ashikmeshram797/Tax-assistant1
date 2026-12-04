## AI Tax Assistant

An AI-powered tax assistance platform designed to simplify income tax-related queries, tax calculations, document processing, and Income Tax Return (ITR) assistance.

## Overview

AI Tax Assistant is a web-based application that helps users understand income tax concepts and manage tax-related activities through an interactive interface.

The platform combines Artificial Intelligence, Natural Language Processing (NLP), document extraction, and web technologies to provide tax-related assistance.

## Key Features

- AI Tax Chatbot: Ask tax-related questions and receive AI-generated responses.
- Voice Assistant: Interact with the tax assistant using voice input.
- ITR Assistance: Fill and manage income tax return information through the application.
- Form 16 Document Extraction: Extract relevant financial information from PDF and image documents.
- OCR Processing: Process scanned documents and images using OCR technology.
- Tax Calculator: Calculate estimated income tax based on provided information.
- Tax Guidance: Access tax-related guidance, tax applicability information, and deduction details.
- User Authentication: User registration, login, OTP verification, and CAPTCHA integration.
- Payment Management: Maintain payment history and generate PDF payment receipts.
- Chat History: Save and retrieve previous chatbot conversations.
- Dashboard: Access user information, saved drafts, ITR records, and payment history.
- Admin Dashboard: View tax-related records.

## Technology Stack

## Frontend

- React.js
- TypeScript
- Vite
- Axios
- React Router
- Framer Motion
- Recharts

## Backend

- Python
- Flask
- Flask-CORS
- Flask-SocketIO

## Database

- PostgreSQL
- Psycopg2

## Artificial Intelligence and NLP

- Google Gemini 2.5 Flash
- Scikit-learn
- TF-IDF Vectorization
- Cosine Similarity

## Document Processing

- Tesseract OCR
- PDFPlumber
- OpenCV
- Pillow
- PDF processing utilities

## Third-Party Integrations

- SendGrid
- Fast2SMS
- Razorpay
- Google reCAPTCHA

## Project Structure
'''text
Tax-assistant1/
│
├── backend/
│   ├── app.py
│   ├── tax_nlp.py
│   ├── tax_data.json
│   ├── requirements.txt
│   └── .env.example
│
├── tax-assistant/
│   └── tax-frontend/
│       ├── public/
│       ├── src/
│       │   ├── components/
│       │   ├── context/
│       │   ├── pages/
│       │   ├── routes/
│       │   ├── services/
│       │   ├── App.tsx
│       │   └── main.tsx
│       ├── package.json
│       └── vite.config.ts
│
├── package.json
└── README.md

## Installation and Setup

## Prerequisites

## Install the following before running the project:

- Python 3.x
- Node.js and npm
- PostgreSQL
- Tesseract OCR
- Git

1. Clone the Repository

git clone https://github.com/ashikmeshram797/Tax-assistant1.git
cd Tax-assistant1

2. Backend Setup

cd backend

python -m venv venv

Activate the virtual environment on Windows:

venv\Scripts\activate

Install Python dependencies:

pip install -r requirements.txt

Create a ".env" file using ".env.example" and configure the required environment variables.

3. Configure Environment Variables

Configure the following variables as required by the enabled features:

DATABASE_URL=your_postgresql_database_url
GEMINI_API_KEY=your_gemini_api_key
FLASK_SECRET_KEY=your_secret_key

RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret

SENDGRID_API_KEY=your_sendgrid_api_key
FAST2SMS_API_KEY=your_fast2sms_api_key
RECAPTCHA_SECRET_KEY=your_recaptcha_secret_key

Ensure that the required PostgreSQL database and application tables are created before starting the backend.

4. Run the Backend

Run this command from the "backend" directory:

python app.py

Backend default URL:

http://localhost:5000

5. Frontend Setup

Open a new terminal:

cd tax-assistant/tax-frontend

Install dependencies:

npm install

Create a frontend ".env" file:

VITE_API_URL=http://localhost:5000

Start the development server:

npm run dev

Open the local URL displayed by Vite in your browser.

## Application Modules

Module| Description
AI Tax Chat| AI-powered tax-related question answering
Voice Assistant| Voice-based interaction
ITR Assistance| Income tax return form assistance
Document Processing| Form 16 extraction and OCR
Tax Calculator| Estimated tax calculation
User Dashboard| User profile, drafts, and history
Payment Management| Payment records and receipt generation
Admin Panel| Tax and payment record overview

## Security and Configuration

- Keep API keys and database credentials in environment variables.
- Never commit ".env" files or private credentials.
- Use secure password hashing and session configuration.
- Validate uploaded files and user inputs.
- Restrict access to sensitive user and tax records.

## Disclaimer

This project is intended for educational and informational purposes.

Tax calculations and AI-generated responses should be independently verified against current official Income Tax Department rules and guidance.

This application is not an official Government of India income tax filing portal. Saving an ITR form within this application does not itself submit the return to the Income Tax Department.

## Future Improvements

- Improve tax calculation accuracy and validation.
- Strengthen document extraction and error handling.
- Enhance data security and authentication.
- Expand multilingual voice interaction.
- Improve testing and deployment documentation.


## 📸 Application Screenshots

### 🔐 Login
![Login](screenshots/login.png)


### 🏠 Homepage
![Homepage](screenshots/homepage.png)

### 📊 Dashboard
![Dashboard](screenshots/dashboard.png)

### 🤖 AI Tax Chatbot
![AI Tax Chatbot](screenshots/ai-chatbot.png)

### 🧮 Tax Calculator
![Tax Calculator](screenshots/tax-calculator.png)

### 📄 ITR Filing
![ITR Filing](screenshots/itr-filling.png)

### 👨‍💼 Admin Panel
![Admin Panel](screenshots/admin.png)

### 💳 Payment
![Payment](screenshots/payment.png)

### 🧾 Payment Details
![Payment Details](screenshots/payment-detials.png)


 ## Project Team

This project was developed collaboratively by the following team members:

1.  Ashik Meshram
2.  Samir Mule
3.  Pooja Age
4.  Vanshika Sawwalakhe
5.  Vaibhav Chaudhari


GitHub: https://github.com/ashikmeshram797

---

If you find this project useful, consider giving the repository a star!
