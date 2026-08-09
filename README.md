# ResumeAnalyzer — Candidate Resume Screening & Matching Platform
Video link - https://youtu.be/tVael9u0uq0?si=ALm0WlI49VYvzbIT

ResumeAnalyzer is a recruiter-focused web platform designed to streamline hiring workflows. It allows recruiters to upload job description documents, automatically extract job requirements, parse multiple TXT resumes, calculate transparent qualification match scores, compare candidates side-by-side, generate assessment reports, and contact candidates directly.

> **Zero External API Rule Compliance**: All resume parsing, keyword taxonomy matching, experience calculations, and scoring algorithms are implemented using built-in native TypeScript features—with no external third-party AI APIs or LLM services.

---

## 🌟 Key Features

### 1. Section 1: Job Description & Requirement Extraction
* **Job Document Upload**: Upload Job Description files (`.txt` format only) or paste raw job description text.
* **Automatic Job Title Detection**: Automatically extracts the target position (e.g., *AI Engineer*, *Senior Backend Engineer*, *Frontend Developer*) from job description headers or filenames.
* **Automated Requirements Extraction**: Parses mandatory skills, preferred skills, minimum experience thresholds, and education requirements directly from the job text.
* **Interactive Skill Manager**: Add, remove, or modify required skills directly in the UI.

### 2. Section 2: Bulk TXT Resume Upload
* **Multi-File Selection**: Drag and drop or select multiple candidate resume files (`.txt` format only).
* **Live Progress Queue**: Real-time queue tracker showing processing status, candidate name extraction, and instant match scores.

### 3. Section 3: Candidate Leaderboard & Qualification Analysis
* **Most Recent Uploads First**: Newly uploaded candidates automatically appear at the top (Line 1) of the candidate list with a prominent **New Upload** badge.
* **Applied Job Opening Breakdown**: Clear column displaying which job role each candidate was evaluated against, along with candidate-specific match percentages.
* **Side-by-Side Candidate Comparison**: Select 2 to 4 candidates to open an instant Side-by-Side Comparison Matrix comparing Match Score %, Experience, Matched Skills, and Missing Requirements.
* **Detailed Candidate Profile Drawer**: Click **"Analyze Person"** to view a full profile drawer with score category breakdowns, key strengths, missing gaps, work history timeline, and raw resume text.
* **Candidate Assessment Report Generator**: One-click generation and download of formatted Candidate Assessment Reports (`.txt` report download).
* **Direct Candidate Emailing**: Integrated email modal with pre-formatted templates (*Schedule Interview*, *Shortlist Notification*, *Rejection Notice*) and direct `mailto:` client dispatch.
* **Candidate History Management**: Delete individual candidates or clear candidate history for specific job roles.

---

## 🛠️ Technology Stack

* **Framework & UI**: React 18, TypeScript, Vite
* **Styling**: Tailwind CSS v4, Custom CSS tokens
* **Icons**: Lucide React Icons
* **Parsing Engine**: Native TypeScript text parser (`lib/parser/builtInParser.ts`)
* **Scoring Engine**: Weighted multi-factor matching engine (`lib/matching/matchingEngine.ts`)
* **Data Storage**: Versioned LocalStorage database service layer (`lib/database/db.ts`)
* **Database Schema (ORM)**: Prisma ORM PostgreSQL models (`prisma/schema.prisma`)

---

## 📂 Project Structure

```
Sense Project/
├── lib/
│   ├── database/
│   │   └── db.ts                   # LocalStorage database service layer
│   ├── matching/
│   │   └── matchingEngine.ts       # 0-100% weighted candidate scoring engine
│   ├── parser/
│   │   ├── builtInParser.ts        # Built-in TXT resume reader & name/skill parser
│   │   └── requirementExtractor.ts  # Job description & title extraction engine
│   ├── report/
│   │   └── reportGenerator.ts      # Assessment report generator & TXT downloader
│   ├── validation/
│   │   └── schemas.ts              # File upload & input validation schemas
│   ├── seedData.ts                 # Sample job roles and realistic candidate profiles
│   └── types.ts                    # TypeScript data models and interfaces
├── prisma/
│   └── schema.prisma               # PostgreSQL Prisma database schema
├── src/
│   ├── components/
│   │   └── candidates/
│   │       ├── CandidateDetailModal.tsx # Candidate profile & analysis drawer
│   │       └── CandidateEmailModal.tsx  # Direct candidate emailing modal
│   ├── App.tsx                     # Main 3-step application layout
│   ├── main.tsx                    # React application entry point
│   └── styles.css                  # Tailwind CSS v4 imports & custom design system
├── index.html                      # HTML entry template (ResumeAnalyzer)
├── package.json                    # Dependencies and npm scripts
├── vite.config.ts                  # Vite build & Tailwind v4 plugin configuration
└── README.md                       # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites
* **Node.js**: v18.0.0 or higher
* **npm**: v9.0.0 or higher

### Installation

1. Clone or navigate into the project workspace directory:
   ```bash
   cd "Sense Project"
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running Locally

Start the Vite development server:
```bash
npm run dev
```
Open your browser at `http://localhost:5173/` (or the port displayed in your terminal).

### Production Build

Build the optimized production bundle:
```bash
npm run build
```

Preview the production build locally:
```bash
npx vite preview
```

---

## 📄 License

This project is created for evaluation purposes under the **ResumeAnalyzer** specification.
