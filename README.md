**SheSync**
AI-Powered, Stigma-Free PCOS Wellness Platform for Bharat

Team: Digital Dynamos
Team Members: Keshav, Tanush, Ajay
--> OVERVIEW <--
SheSync is an empathetic, PCOS-aware wellbeing platform designed for Indian women, from their first period to menopause.

PCOS care currently faces several challenges. More than 60 million Indian women are estimated to live with PCOS, while stigma and lack of awareness can delay diagnosis. Existing cycle trackers often assume a regular 28-day cycle, making them less suitable for irregular or anovulatory PCOS cycles. Additionally, diet guidance, therapy, medical consultation, cycle tracking, and community support are often scattered across different platforms.

SheSync brings these experiences together into one platform through:

AI-powered health assistance
PCOS-aware cycle intelligence
Symptom and mood tracking
Stress-relief activities
Anonymous peer support
Teen/parent education
Specialist consultations
Curated wellness resources

The goal is to create a multilingual, accessible, stigma-free and personalized PCOS wellness ecosystem for Indian women.

--> Tech Stack <--

The project uses a full-stack architecture combining web/mobile interfaces, backend services, AI/ML, secure authentication, healthcare integrations and cloud deployment.

Category	Technology
Frontend	React.js + Tailwind CSS
Mobile	React Native
Backend	Node.js + Express
AI / ML	Claude API + scikit-learn
Database	MongoDB
Authentication	JWT + OAuth 2.0
Security	AES-256
Telehealth	WebRTC / Agora Video SDK
Localization	i18next
Languages	English + Hindi
Storage	AWS S3
Deployment	AWS / Vercel
Containerization	Docker
Payments	Payment Gateway

These technologies and integrations are specified in the project's architecture and technology stack.

4. Setup
Prerequisites

Before running the project, ensure that the required development environment and services are available:

Node.js
npm
MongoDB
Git
Docker (if using containerized deployment)
Installation

Install the required dependencies for the frontend and backend.

Frontend
cd client
npm install
Backend
cd ../server
npm install
Environment Configuration

Configure the required environment variables for:

MongoDB
Authentication
Claude API
AWS services
Other integrations used by the application

Example:

PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
CLAUDE_API_KEY=your_claude_api_key

Note: The PPT does not specify the exact repository URL, environment-variable names, ports, or installation commands. These values should be updated according to the actual GitHub implementation.

Running the Application

Start the backend:

cd server
npm start

Then start the frontend in a separate terminal:

cd client
npm start
5. Features

SheSync consists of 7 integrated working modules, demonstrated in the working prototype.

🤖 AI Health Companion

A multilingual AI-powered health companion designed to provide stigma-free conversational support.

Features:

English and Hindi support
AI-based conversational assistance
Support for questions related to cramps, diet, PMDD and missed periods
Empathetic and accessible interaction
📈 PCOS Cycle Intelligence

A PCOS-aware cycle tracking and prediction system designed specifically for irregular cycles.

Features:

Irregular cycle prediction
Anovulatory cycle awareness
15+ hormonal symptom tracking
Daily mood logging
PCOS-specific cycle intelligence
🧘 Sync Relief Zone

A wellness module focused on stress management.

Features:

Gamified breathing exercises
Stress-relief games
Interactive wellness activities
🤝 Sisterhood Safe Space

An anonymous peer-support community designed to create a judgment-free environment.

Features:

100% anonymous participation
Peer-to-peer support
Safe discussions
Judgment-free community interaction
👩‍👧 Teen / Parent Bridge

A dedicated space for early PCOS education and better communication between teenagers and parents.

Features:

Age-appropriate resources
Shared parent-teen check-ins
Early PCOS education
Improved communication around symptoms
🩺 Consult & Shop

A healthcare and wellness section connecting users with professional support and curated products.

Features:

Verified PCOS specialists
Video consultations
Curated Ayurvedic care
Eco-friendly wellness products
📊 Dashboard & AI Predictions

A centralized dashboard that brings the user's PCOS-related information and AI-generated insights together.

Features:

Cycle information
AI predictions
Symptom tracking
Wellness information
Personalized insights

All seven modules are presented as part of the working prototype in the PPT.

6. Technical Workflow

SheSync follows a layered architecture consisting of the Client Layer, API & Backend Layer, Intelligence Layer, and Data & Integrations Layer.

                    USER
                      │
                      ▼
        ┌──────────────────────────┐
        │       CLIENT LAYER       │
        │                          │
        │ React.js Web Application │
        │ React Native Mobile App  │
        │ Multilingual UI (EN/HI)  │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │    API & BACKEND LAYER   │
        │                          │
        │ Node.js + Express        │
        │ REST API                 │
        │ JWT / OAuth 2.0          │
        │ Rate Limiting            │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │    INTELLIGENCE LAYER    │
        │                          │
        │ Claude API               │
        │ PCOS Prediction Model    │
        │ Symptom Matrix Engine    │
        └────────────┬─────────────┘
                     │
                     ▼
        ┌──────────────────────────┐
        │ DATA & INTEGRATIONS      │
        │                          │
        │ MongoDB                  │
        │ AWS S3                   │
        │ Telehealth Video SDK     │
        │ Payment Gateway          │
        └──────────────────────────┘
Workflow Explanation

1. User Interface

Users interact with SheSync through the React.js web application or React Native mobile application. The interface supports English and Hindi through the localization layer.

2. Authentication & Backend

User requests are handled through the Node.js + Express REST API. JWT/OAuth 2.0 is used for authentication, with rate limiting included at the API layer.

3. Data Management

User and cycle data are managed using MongoDB. AWS S3 is included for storage and additional integrations support telehealth and payments.

4. AI & Intelligence

The intelligence layer consists of:

Claude API for the AI Health Companion
PCOS Cycle Prediction Model for cycle intelligence
Symptom Matrix Engine for symptom-related processing

These components form the core AI/ML functionality of SheSync.

5. Personalized Experience

The processed information powers the platform's major modules, including cycle predictions, AI health assistance, wellness activities, community support, teen/parent resources, and specialist consultation.

Optional: Scalability & Future Scope

Although the submission specifically asks for six README components, adding this section will make the README more complete because the PPT contains a dedicated scalability section.

SheSync is designed to scale beyond its initial PCOS use case.

Regional Expansion
Tamil
Telugu
Bengali
Marathi
Additional Indian regional languages
Wearable Integration

Future integration with Fitbit and Noise can provide additional real-time wellness signals such as sleep and cortisol-related data.

Healthcare Partnerships

Potential insurance and CSR partnerships can help provide subsidized specialist consultations at scale.

Beyond PCOS

The same platform can potentially be extended to:

PCOD
Thyroid
Menopause
Fertility care

The PPT specifically highlights EN + HI support, readiness for 10+ regional languages, wearable integration, healthcare partnerships, and expansion beyond PCOS.# SheSync
