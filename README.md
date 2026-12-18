#  Interview-AI – AI-Powered Interview Preparation Platform

\<p align="center">   \<b>Prepare Smarter. Interview Better. Get Hired Faster.\</b> \</p>

**Interview-AI** is a Full Stack + Generative AI-powered platform designed to help job seekers prepare for interviews more effectively. It analyzes resumes against job descriptions and candidate self-descriptions, generates personalized interview questions, identifies skill gaps, creates preparation roadmaps, and generates ATS-friendly resumes using AI.

The platform combines modern web technologies with Google's Gemini AI to deliver personalized career preparation insights through an interactive dashboard.

---

##  Key Features

###  1. Secure Authentication

- User registration and login.
- JWT-based authentication.
- Protected routes and secure access.
- Input validation using Zod.

###  2. AI-Powered Resume Analysis

- Upload resumes in PDF format.
- Provide a job description and self-description.
- Extract and analyze resume content.
- Evaluate candidate compatibility with job requirements.
- Generate an AI-powered match score.

###  3. Interview Question Generation

- Personalized technical interview questions.
- Behavioral and HR interview questions.
- Questions based on candidate skills and experience.
- Job-specific interview preparation.

###  4. Skill Gap Analysis

- Identify skills matching job requirements.
- Detect missing or weak skills.
- Generate actionable improvement recommendations.
- Help candidates focus on important areas.

###  5. Personalized 7-Day Preparation Plan

- AI-generated 7-day interview preparation roadmap.
- Daily learning goals and tasks.
- Focused technical and behavioral preparation.
- Structured preparation based on identified skill gaps.

###  6. AI Resume Generation

- Generate ATS-friendly resumes using AI.
- Customize resume content based on job requirements.
- Generate professional PDF resumes.
- Automated PDF generation using Puppeteer.

###  7. Interactive Preparation Dashboard

- View AI-generated interview reports.
- Track match scores and skill gaps.
- Access technical and behavioral questions.
- Follow personalized preparation plans.
- Manage interview preparation in one place.

---

##  Tech Stack

| Technology | Purpose                   |
| ---------- | ------------------------- |
| React.js   | Frontend development      |
| Node.js    | Backend runtime           |
| Express.js | REST API development      |
| MongoDB    | Database                  |
| Mongoose   | Database modeling         |
| JWT        | Authentication            |
| Gemini AI  | Generative AI integration |
| Puppeteer  | PDF generation            |
| Zod        | Data validation           |

---

##  Application Workflow

```text
        User Registration / Login
                  |
                  v
          Secure Authentication
                  |
                  v
       Upload Resume (PDF Format)
                  |
                  v
      Enter Job Description & 
          Self Description
                  |
                  v
          AI-Powered Analysis
                  |
          +-------+-------+
          |       |       |
          v       v       v
       Match   Skill Gap  Interview
       Score   Analysis   Questions
          |       |       |
          +-------+-------+
                  |
                  v
       7-Day Preparation Roadmap
                  |
                  v
       AI Resume Generation
                  |
                  v
          PDF Report Export
```

---

##  Project Structure

```text
Interview-AI/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── assets/
│       ├── hooks/
│       ├── context/
│       └── App.jsx
│
├── Backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── config/
│   ├── uploads/
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

*Note: Update the folder structure according to your actual repository.*

---

##  Installation & Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd Interview-AI
```

### 2. Setup Backend

```bash
cd Backend
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the Backend directory.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Add any other environment variables required by your implementation.

**Important:** Never upload your actual `.env` file or API credentials to GitHub.

### 4. Start Backend Server

```bash
npm run dev
```

### 5. Setup Frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

---

##  How AI Integration Works

Interview-AI uses Google's Gemini AI to process candidate information and generate personalized interview preparation insights.

The system uses:

1. Resume content extracted from uploaded PDF files.
2. Job description to understand employer requirements.
3. Candidate self-description to understand individual strengths and experience.
4. Structured prompts to generate relevant AI responses.
5. AI-generated analysis to provide match scores, interview questions, skill gaps, and preparation recommendations.

---

##  Application Screenshots

Add your actual project screenshots below to showcase the user interface.

| Feature            | Screenshot                      |
| ------------------ | ------------------------------- |
| Dashboard          | Add dashboard screenshot        |
| Resume Analysis    | Add analysis screenshot         |
| Interview Report   | Add report screenshot           |
| Skill Gap Analysis | Add skill gap screenshot        |
| Resume Generation  | Add generated resume screenshot |

---

##  Future Enhancements

- AI-powered mock interview simulation.
- Voice-based interview practice.
- Real-time answer evaluation.
- Interview performance tracking.
- Advanced resume optimization.
- Integration with job portals.

---

##  Project Objective

The objective of Interview-AI is to simplify interview preparation by combining Full Stack Development and Generative AI.

Instead of relying on generic interview preparation resources, the platform provides personalized insights based on a candidate's resume, target job description, and individual experience.

It helps candidates understand their strengths, identify improvement areas, and prepare strategically for their desired roles.

---

##  Developer

**Aadesh Sharma**

Full Stack Developer | Generative AI Enthusiast

- GitHub: https://github.com/aadesh73132/AI-Powered-Interview-Preperation-Platform
- Live Link: https://interview-genai.onrender.com
---

\<p align="center">
&#x20; ⭐ If you find this project interesting, consider giving it a star!
\</p>

\<p align="center">
&#x20; \<b>Built with ❤️ using Full Stack Development & Generative AI.\</b>
\</p>
