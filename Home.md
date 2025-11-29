# Minterviewer — Official Technical Documentation

Welcome to the official documentation of **Minterviewer**, an advanced AI-driven mentorship and interview-preparation platform designed to elevate the professional readiness of students, graduates, and job seekers. By integrating artificial intelligence, human mentorship, structured career guidance, and modern web technologies, Minterviewer provides a scalable, interactive, and intelligent ecosystem for employability development.

The system focuses on bridging a critical gap in today’s job market: the lack of accessible, personalized, and effective tools that help individuals practice interviews, build strong resumes, receive expert feedback, and track their long-term progress. Minterviewer addresses this through a carefully engineered combination of **AI automation**, **real-time collaboration**, and **data-driven evaluation**.

The platform supports:
- AI mock interviews with automated scoring  
- Real mentor sessions with scheduling tools  
- A professional CV Builder with ATS analysis  
- Real-time messaging and notification systems  
- A performance dashboard for tracking growth  

This documentation serves as a comprehensive technical reference for contributors, maintainers, academic reviewers, and anyone seeking to understand the architecture, technologies, and operational flow of the system.

---

## 🌍 Project Vision

Minterviewer aims to create a **smart, inclusive, and scalable digital ecosystem** that empowers users to:
- Practice confidently for job interviews  
- Improve soft and technical skills  
- Build ATS-friendly CVs  
- Connect with mentors  
- Receive AI-driven insights and recommendations  

The platform merges **machine intelligence** with **human expertise**, offering a hybrid experience unmatched by traditional training systems.

---

## 🔧 Technologies, Tools & Architecture

Minterviewer is built using a modern, component-based, and scalable architecture that separates concerns across frontend, backend, AI services, and data layers.

### **Frontend**
- **Next.js 14 (App Router)** — Modern SSR/CSR hybrid architecture  
- **React 18** — Component-based UI with optimized rendering  
- **TypeScript** — Strict typing & safer codebase  
- **Tailwind CSS** — Utility-first styling  
- **Shadcn/UI Components** — Reusable design system  
- **Framer Motion** — Smooth UX animations  
- **Lucide Icons** — Clean vector icons  
- **Client State Persistence** via `sessionStorage`

### **Backend**
- **Node.js** + **Next.js API Routes**  
- **MongoDB**   
- **Firebase Firestore** — Chat & live notifications  
- **Secure Authentication**:
  - JWT  
  - Role-based authorization (mentor/mentee/admin)

### **AI & Intelligent Processing**
- **Google Gemini API** for:
  - Interview scoring  
  - Behavioral/soft skills insights  
  - CV analysis & keyword extraction  
- **Affinda API**:
  - PDF resume parsing  
  - Structured data extraction (Experience, Education, Skills…)

### **Messaging & Notifications**
- Real-time Firestore listeners  
- Conversations, direct messages, typing indicators  
- Unread message counters  
- Push-style notifications system

### **CV Builder & Analysis Engine**
A core part of the platform includes:
- Multi-step CV builder (Type → Target → Personal → Experience → Education → Skills → Projects → Summary → Preview)
- ATS score calculation (based on keywords, clarity, structure)
- AI-generated strengths, weaknesses, improvements, and red flags
- Resume history tracking per mentee
- Downloadable HTML resume templates

---

## 🧩 Key Features Breakdown

### **1. AI Mock Interview System**
- Conduct interviews using AI  
- Evaluate tone, clarity, confidence  
- Provide automated real-time feedback  
- Score communication & content quality  
- Store results and progress over time  

### **2. Mentor–Mentee Interaction**
- Schedule training sessions  
- Chat in real-time  
- Share tasks & notes  
- Manage expectations and milestones  

### **3. CV Builder + ATS Analyzer**
- Professional resume creation  
- Upload and parsing of existing CVs  
- AI analysis report (score + insights)  
- Keyword matching vs job description  
- Recommendations for improvement  

### **4. Real-Time Messaging**
- Firebase-powered chat  
- Delivered/read statuses  
- Clean UI for direct communication  
- Notifications for new messages  

### **5. Performance Dashboard**
- Tracks interview progress  
- Skill improvement indicators  
- CV version history  
- Mentor feedback summaries  

### **6. Peer-to-Peer Learning Community**
- Skill exchange between users  
- Earn points and recognition  
- Share knowledge  
- Promote collaboration and leadership skills  

---

## 📘 Purpose of This Wiki

This Wiki provides:
- Full system architecture  
- Module-level explanations  
- Data model documentation  
- API workflows  
- CV builder structure  
- Gemini integration pipeline  
- Firestore messaging logic  
- Deployment notes  
- Diagrams & examples  

It enables:
- Developers to contribute confidently  
- Reviewers to understand the technical depth  
- Students to expand the project  
- The department to evaluate the project academically  

Use the sidebar to navigate to the specific documentation for each module of Minterviewer.
