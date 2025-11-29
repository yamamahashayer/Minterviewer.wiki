# **Minterviewer — Official Technical Documentation**

Welcome to the official documentation for **Minterviewer**, an AI-powered mentorship and interview-preparation platform designed to enhance the career readiness of students, graduates, and job seekers.  
The system enables ATS-friendly resume building, AI-driven feedback, structured preparation, and long-term performance tracking through **AI automation**, **real-time collaboration**, and **data-driven evaluation**.

## **Project Architecture – Layered Structure**

- **Presentation Layer (Frontend):**  
  Handles the user interface, page rendering, and all client-side interactions.  
  **Technologies:** Next.js (App Router), React, TailwindCSS.

- **Application Layer (Backend Logic):**  
  Processes API requests, validates inputs, and manages server-side operations.  
  **Technologies:** Next.js Route Handlers, Node.js.

- **Data Access Layer (Database Models):**  
  Defines schema-based models and manages all communication with the database.  
  **Technologies:** MongoDB.

- **AI Integration Layer (External Services):**  
  Handles external connections for resume parsing, evaluation, and analysis.  
  **Technologies:** Google Gemini API, Affinda API.

- **Real-Time Communication Layer:**  
  Supports messaging, notifications, and live updates across the platform.  
  **Technologies:** Firestore.

## **Technologies and Versions**

Below are the official versions used in the **Minterviewer** platform, based directly on the project’s `package.json`:

- **Next.js:** `16.0.0`  
- **React:** `19.2.0`  
- **React DOM:** `19.2.0`  
- **TailwindCSS:** `4.1.16`  
- **Radix UI Components:** `1.x` series  
- **Lucide React:** `0.548.0`  
- **Framer Motion:** `12.23.24`  
- **Styled Components:** `6.1.19`  

### **Backend & Server**
- **Node.js (required):** `>= 18`  
- **MongoDB Driver:** `6.20.0`  
- **Mongoose:** `8.19.2`  
- **bcryptjs:** `3.0.3`  
- **jsonwebtoken (JWT):** `9.0.2`  
- **nodemailer:** `7.0.10`  

### **AI & Parsing**
- **Google GenAI (Gemini):** `1.29.0`  
- **pdf-parse:** `2.4.5`  
- **puppeteer:** `24.28.0`  
- **html-to-docx:** `1.8.0`  
- **html-docx-js:** `0.3.1`  

### **Realtime Services**
- **Firebase:** `12.5.0`  
- **Firestore:** Included in Firebase package  

### **Form Handling & Utilities**
- **react-hook-form:** `7.65.0`  
- **react-hot-toast:** `2.6.0`  
- **clsx:** `2.1.1`  
- **date-fns:** `4.1.0`  
- **class-variance-authority:** `0.7.1`  

### **Development Tools**
- **TypeScript:** `^5`  
- **ESLint:** `9`  
- **eslint-config-next:** `16.0.0`  
- **@types/node:** `^20`

## **System Requirements**
To develop, run, and deploy the **Minterviewer** platform, the following system requirements must be met:

- **Node.js:** Version `18` or higher (required by Next.js 16)
- **npm / pnpm / yarn:** Latest stable version (for dependency management)
- **MongoDB:** Version `6.x` or higher (for database operations)
- **Firebase Account:** Required for Firestore real-time messaging and notifications
- **Google GenAI API Key:** Required for Gemini-based resume analysis
- **Affinda API Key:** Required for PDF/DOC resume parsing
- **Modern Web Browser:** Chrome, Firefox, Edge, or Safari (for running the frontend)
- **Operating System:** Windows, macOS, or Linux

### **Recommended Development Tools**
- **Visual Studio Code:** Latest version  
- **Git:** Version control  
- **Postman / Thunder Client:** For API testing  
- **TypeScript:** Included in the project (`^5.x`)
