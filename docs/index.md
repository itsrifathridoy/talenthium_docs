# Talenthium Documentation

Welcome to the **Talenthium** documentation! This comprehensive guide covers everything you need to know about the platform and how to make the most of it.

---

## 1. Introduction

### Problem Statement
In today's competitive tech landscape, traditional hiring relies on static resumes and keyword matching. Developers struggle to prove their actual skills, recruiters can't evaluate real capabilities, and talented individuals get overlooked due to systemic biases. The gap between developer potential and recruitment opportunities grows wider every day.

### Motivation
We believe in a future where:
- **Developers** showcase real work through live projects, not just written claims
- **Recruiters** discover authentic talent through demonstrated capabilities
- **Mentors** guide the next generation with meaningful engagement
- **Communities** build around shared learning and growth

### Solution
**Talenthium** is an integrated platform that bridges this gap by enabling real-world skill demonstration, intelligent talent discovery, and guided professional growth. It's more than just a hiring platform — it's a living space for developers to grow, showcase, and get discovered.

---

## 2. Features

### Feature 1: Live Project Deployment
**Technical Details:**
- **Technique**: Docker containerization with persistent storage and automatic scaling
- **Language**: Multi-language support (Node.js, Python, Java, Go, etc.)
- **Code**: Uses `ProjectService` microservice with deployment orchestrator
- **API Endpoint**: `POST /api/projects/{id}/deploy` - Deploy a project to live environment
- **Function Name**: `deployProject()` in ProjectDeploymentController

**Non-Technical Language:**
Deploy and showcase your projects with real-time access. Your code runs on the internet where recruiters can see it working live.

**Use Cases - How It Works:**
- **Programmer** (Developer): "I built a web app with React and Node.js. I containerize it with a Dockerfile, commit to GitHub, and trigger deployment through Talenthium. The system automatically assigns a unique URL and monitors the deployment."
- **User** (Recruiter): "When viewing a developer's profile, I see 'Live Project' with a clickable URL. I click it, the app loads, I can interact with it, see it performing in real-time, and verify the developer's technical capabilities firsthand."

**Step-by-step workflow:**
1. Developer pushes Dockerfile to GitHub repository
2. Triggers `POST /api/projects/{id}/deploy` with GitHub repo details
3. System pulls repo, builds Docker image, spins up container
4. Assigns unique URL like `https://projects.talenthium.com/dev-name/project-name`
5. Recruiter visits URL, interacts with live application
6. System tracks performance metrics (uptime, response time, errors)

---

### Feature 2: Dynamic Portfolio Builder
**Technical Details:**
- **Technique**: GitHub webhook integration with real-time sync and incremental updates
- **Language**: React frontend with GraphQL API mutations
- **Code**: Automatic parsing and extraction of `package.json`, `requirements.txt`, `pom.xml`, `go.mod`
- **API Endpoint**: `GET /api/portfolio/{userId}` - Fetch portfolio; `POST /api/portfolio/sync` - Trigger sync
- **Function Name**: `syncPortfolioFromGithub()` in PortfolioService, `parseProjectMetadata()` in MetadataParser

**Non-Technical Language:**
Your portfolio and CV update automatically based on your GitHub work. No manual updates needed — everything stays fresh as you code.

**Use Cases - How It Works:**
- **Programmer** (Developer): "I'm working on 5 projects. I push code to GitHub regularly. Every time I push, Talenthium automatically detects my commits via webhook, extracts project info (tech stack, README, dependencies), updates my portfolio page within seconds, and refreshes my CV."
- **User** (Recruiter): "When I view a developer's profile, I see their 10 projects with descriptions, tech stacks, deployment links, and last updated timestamps. The data is always current because it syncs automatically from GitHub."

**Step-by-step workflow:**
1. Developer enables GitHub webhook in Talenthium settings
2. Developer pushes code to GitHub repository
3. GitHub sends webhook event to Talenthium API
4. `syncPortfolioFromGithub()` parses repository metadata
5. System extracts tech stack, project description, contributors
6. Portfolio page updates automatically within 30 seconds
7. Recruiter sees updated information without refresh delay

---

### Feature 3: Real-time Pair Programming
**Technical Details:**
- **Technique**: WebSocket connection with shared code editor using Operational Transform (OT) algorithm
- **Language**: JavaScript (frontend) with Node.js backend; uses CodeMirror editor
- **Code**: Implemented in `collaboration-service` with Redis for session state management
- **API Endpoint**: `WS /api/pair-program/session/{sessionId}` - WebSocket for real-time updates
- **Function Name**: `initiatePairSession()` in CollaborationController, `broadcastCodeChanges()` in SyncManager

**Non-Technical Language:**
Two developers write code together in real-time. Changes sync instantly like Google Docs for coding — you see each other's cursors, edits appear live, and you can chat while coding.

**Use Cases - How It Works:**
- **Programmer** (Developer 1): "I start a pair programming session from my dashboard, get a unique session URL, share it with a peer. We both open the same editor. When I type code, my peer sees it appear instantly. We can both edit the same file, use different cursors, and see real-time execution."
- **User** (Developer 2/Student): "I join my friend's session via the URL. I see their code and cursor. When I type something, they see it immediately. We debug together, test code, and learn from each other in real-time."

**Step-by-step workflow:**
1. Developer A clicks "Start Pair Session" in dashboard
2. System generates unique sessionId and shares URL
3. Developer A and B both open the editor interface
4. WebSocket connects both to `/api/pair-program/session/{sessionId}`
5. When A types code, changes are sent via WebSocket using OT algorithm
6. Changes appear on B's screen within milliseconds
7. Both can edit simultaneously; conflicts are resolved by OT algorithm
8. Cursor positions are synchronized for awareness
9. Code execution happens on shared backend, output displayed to both

---

### Feature 4: AI-Powered Mock Interviews
**Technical Details:**
- **Technique**: LLM-based (GPT-4) question generation with real-time code evaluation using sandboxed execution
- **Language**: Python backend for AI integration; Java for code execution sandbox
- **Code**: Interview questions generated by `interview-service` using prompt templates and difficulty levels
- **API Endpoint**: `POST /api/interviews/mock/generate` - Generate questions; `POST /api/interviews/mock/evaluate` - Evaluate answers
- **Function Name**: `generateInterviewQuestions()` in InterviewService, `evaluateCodeResponse()` in EvaluationEngine

**Non-Technical Language:**
Practice technical interviews with an AI that asks questions, listens to your answers, runs your code, and gives detailed feedback on what you did well and what to improve.

**Use Cases - How It Works:**
- **Programmer** (Job Seeker): "I select 'Easy' difficulty and 'Data Structures' topic. The AI generates 3 random questions about arrays/linked lists. I read question 1, write code in the editor, run tests, submit. The AI evaluates my solution: 'Good approach but 15% slower than optimal. Try using HashMap instead of nested loops.' I get a score and move to question 2."
- **User** (Learner): "I do unlimited mock interviews. After each question, I get feedback: 'Your solution is O(n²) but could be O(n). Here's a hint: sort first.' Over time, I see my scores improving and feel confident for real interviews."

**Step-by-step workflow:**
1. Job seeker selects difficulty (Easy/Medium/Hard) and topic (Arrays, Trees, DP, etc.)
2. Calls `POST /api/interviews/mock/generate` with parameters
3. AI generates 3 unique questions for this session via GPT-4 prompt
4. Question displays with problem description and examples
5. Seeker writes code in provided editor (language selection: Python, Java, JS, etc.)
6. Seeker clicks "Run Tests" → code executes in sandbox
7. System validates output against hidden test cases
8. `evaluateCodeResponse()` checks: correctness (0-100%), time complexity, space complexity
9. AI generates feedback: "Solution is correct but has O(n²) time. Optimal approach uses sorting."
10. Score is recorded, seeker can retry or move to next question
11. After session, detailed report shows: topics covered, scores, weak areas, recommendations

---

### Feature 5: Mentorship Program
**Technical Details:**
- **Technique**: Matching algorithm based on multi-factor experience scoring with skill vector similarity
- **Language**: Java Spring Boot for business logic and scoring calculations
- **Code**: Mentor eligibility computed with weighted factors: Portfolio Quality (20%), Interview Performance (25%), GitHub Activity (15%), Peer Reviews (20%), Community Engagement (20%)
- **API Endpoint**: `POST /api/mentors/request` - Request mentor; `GET /api/mentors/eligible` - Check eligibility
- **Function Name**: `calculateMentorEligibility()` in MentorService, `matchMentorWithMentee()` in MatchingEngine

**Non-Technical Language:**
Connect with experienced developers who guide your career growth. They review your code, answer questions, and help you navigate your development journey through regular mentoring sessions.

**Use Cases - How It Works:**
- **Programmer/Mentor** (Experienced Dev): "After 5 years of professional experience and strong GitHub contributions, I apply to become a mentor. The system evaluates my portfolio (impressive projects = 18/20), recent interviews (all passed = 25/25), GitHub activity (100+ commits/month = 15/15), peer reviews I've done (helpful feedback = 18/20), community contributions (tech talks = 18/20). Total: 94/100. I'm approved! Now mentees can request me."
- **User/Mentee** (Junior Dev): "I request a mentor interested in React and backend. The system matches me with Sarah who has 5+ years experience with those skills. We schedule a 1-hour call weekly. Sarah reviews my code, suggests architectural improvements, helps me debug, and guides my career decisions."

**Step-by-step workflow:**
1. Experienced developer fills mentor application
2. System calculates eligibility score: `calculateMentorEligibility()`
   - Portfolio analysis: Evaluates deployed projects, code quality, impact
   - Interview scores: Pulls past mock interview results
   - GitHub activity: Analyzes commit frequency, code reviews given
   - Peer reviews: Counts constructive feedback provided
   - Community: Checks conference talks, blog posts, open source contributions
3. If score ≥ 80/100, user gets approved as mentor
4. Junior developer posts mentorship request with interests/goals
5. `matchMentorWithMentee()` finds top matching mentors
6. Suggestions displayed, junior selects preferred mentor
7. Request sent, mentor accepts/declines
8. Once accepted, mentorship session booking opens
9. They schedule weekly 1-hour sessions (video call integrated)
10. Sessions tracked for mentor rating and mentee progress tracking

---

### Feature 6: Live Technical Interviews
**Technical Details:**
- **Technique**: Integrated IDE with WebRTC for real-time video/audio, collaborative whiteboard using Canvas, synchronized editor state
- **Language**: Full-stack architecture: Java backend (Spring Boot), React frontend with Redux
- **Code**: Implemented in `interview-service` using `ExecutionService` for code execution, `WebRTCManager` for video
- **API Endpoint**: `POST /api/interviews/schedule` - Schedule; `WS /api/interviews/live/{interviewId}` - Live session
- **Function Name**: `initiateLiveInterview()` in InterviewController, `executeCode()` in ExecutionService

**Non-Technical Language:**
Interviewer and candidate see each other via video camera, can both write and edit code in a shared IDE, run that code with test cases, draw on a whiteboard to brainstorm, and have a real conversation about the solution.

**Use Cases - How It Works:**
- **Programmer/Interviewer** (Hiring Manager): "I schedule an interview with a candidate for 1 hour. The system generates a unique session link. At the scheduled time, I click 'Start Interview'. A video call opens where I can see the candidate. I paste a coding problem into the shared editor. We can both see and edit the code. When they run code, both see output. I can draw on the whiteboard too. I take notes which are automatically recorded."
- **User/Candidate** (Job Applicant): "At interview time, I join via the link. I see the interviewer via video. The problem appears in the editor. I write code, they can see it in real-time. I click 'Run' to test my solution. We discuss the approach. They draw on whiteboard explaining feedback. The whole thing is recorded so I can review later."

**Step-by-step workflow:**
1. Recruiter clicks "Schedule Interview" with candidate
2. Both get email with unique sessionId and meeting link
3. At interview time, both click link → joins `live/{interviewId}` WebSocket
4. `initiateLiveInterview()` initializes session: video, editor, whiteboard
5. WebRTC negotiates peer connection for video/audio stream
6. Interviewer pastes problem statement into shared editor
7. Code editor connected to same Redis state as candidate's editor
8. Candidate types code → changes broadcast to interviewer's screen in real-time via OT algorithm
9. Candidate clicks "Run Code" → `executeCode()` runs in isolated sandbox
10. Test case results displayed to both (pass/fail, output, execution time)
11. Both can draw on Canvas-based whiteboard to explain concepts
12. Chat sidebar for quick communication
13. Session recording automatically transcribed and stored
14. After 1 hour, session ends, both get feedback/notes summary

---

### Feature 7: Smart Job Matching
**Technical Details:**
- **Technique**: Machine learning-based similarity scoring using word embeddings (Word2Vec) and cosine similarity
- **Language**: Python for ML pipeline, Java for serving recommendations
- **Code**: Trained embedding model in `job-service` that compares developer skill vectors with job requirement vectors
- **API Endpoint**: `GET /api/jobs/matched?userId={id}` - Get matched jobs; `GET /api/developers/recommendations?jobId={id}` - Get candidates
- **Function Name**: `getJobRecommendations()` in JobRecommendationService, `calculateSimilarity()` in EmbeddingEngine

**Non-Technical Language:**
The system learns about your skills and experience, then finds jobs where you'd be a great fit. The best matches appear at the top of your job list.

**Use Cases - How It Works:**
- **Programmer** (Backend Developer): "I update my profile with skills: Python, Django, PostgreSQL, AWS, 3 years experience. I save it. When I browse jobs next, the list is sorted by relevance. A 'Senior Backend Engineer (Python)' job appears first with 95% match. Lower down is a 'Frontend React Role' at 22% match. The system understood my skills."
- **User/Job Seeker**: "When I apply to jobs, I see a match percentage. 92% match means this job aligns perfectly with my experience. 45% match might be stretch or growth role. I can see exact skill gaps if match is low: 'You have Django but this needs FastAPI'."

**Step-by-step workflow:**
1. Developer's profile contains: skills, experience, projects, GitHub contributions
2. ML model converts developer profile to embedding vector (skill space)
3. Each job has: required skills, experience level, tech stack
4. ML model converts job description to embedding vector in same space
5. When developer browses jobs, system calls `getJobRecommendations(userId)`
6. For each job, `calculateSimilarity()` computes cosine similarity: -1 to 1 (1 = perfect match)
7. Jobs sorted by similarity score, presented descending (highest match first)
8. Match percentage = (similarity + 1) / 2 * 100 to normalize to 0-100
9. Developer clicks job with 92% match → sees exact matched skills: [Python ✓, Django ✓, PostgreSQL ✓, DevOps ✗]
10. Unmatched skills shown as "growth opportunities" or "learn before applying"

---

### Feature 8: AI-Powered Recruitment (Candidate Ranking)
**Technical Details:**
- **Technique**: Multi-factor ranking using weighted scores: Portfolio Quality (30%), Interview Performance (35%), Activity Metrics (20%), Skill Match (15%)
- **Language**: Java with Spring Data for database queries
- **Code**: Ranking algorithm in `shortlist-service` with configurable weights, stored in configuration
- **API Endpoint**: `POST /api/candidates/rank` - Rank all applicants for job; `GET /api/candidates/ranked?jobId={id}` - Get ranked list
- **Function Name**: `rankCandidates()` in ShortlistingService, `calculateCandidateScore()` in ScoringEngine

**Non-Technical Language:**
When you post a job and get 50 applicants, the system automatically scores each one based on portfolio quality, how well they did on interviews, how active they are, and skill match. The best fits appear at the top, reducing bias.

**Use Cases - How It Works:**
- **Recruiter** (Hiring Manager): "I posted a job for 'Full-Stack Developer'. 47 applications came in. Instead of manually reviewing resumes (8+ hours), I click 'Rank Applicants'. The system calculates scores: John (94), Sarah (91), Mike (73), etc. I see John and Sarah at top with 'Strong match' badge. I shortlist them for interviews in 2 minutes vs 8 hours."
- **Platform User** (Job Seeker/Candidate): "The ranking is transparent and fair. It's not about resume format or keywords. It's based on: 'Your portfolio shows 5 completed projects (9/10 quality)', 'Your last interview was 88%', 'You commit to GitHub weekly (active)', 'Your skills match 88% of job requirements'. The ranking is explainable."

**Step-by-step workflow:**
1. Recruiter posts job: "Senior Backend Engineer, Python, AWS, Docker"
2. Candidates browse and 47 apply
3. Recruiter clicks "Rank Applicants" → calls `POST /api/candidates/rank` with jobId
4. For each applicant, system calculates scores:
   - **Portfolio Score** (0-30): Analyzes deployed projects, GitHub stars, code complexity → John: 27/30
   - **Interview Performance** (0-35): Pulls last 3 mock interviews, averages score → John: 32/35
   - **Activity Metrics** (0-20): GitHub commits/month, code reviews given → John: 18/20
   - **Skill Match** (0-15): Compares resume/profile skills to job requirements → John: 15/15
5. Total score = 27 + 32 + 18 + 15 = **92/100** for John
6. Same calculation for all 47 applicants
7. Results sorted: John (92) → Sarah (91) → Mike (73) → ... → Bob (42)
8. Recruiter sees top-10 ranked candidates with scores and "Strong Match" / "Good Candidate" / "Consider" badges
9. Can click each candidate to see score breakdown: "Your portfolio (27/30) shows impressive AWS projects. Interviews (32/35) - excellent problem solving."
10. Shortlist top 3, send interview invites in one click

---

## 3. User Types

### **Developers**
Build a strong professional presence, track your growth, apply for opportunities, and collaborate with peers and mentors.
- **Getting Started**: [Registration & Profile Setup](developer-guide/registration.md)
- **Key Features**: Projects, Portfolio, Mock Interviews, Mentorship, Job Applications

### **Recruiters**
Discover authentic talent through real portfolios, conduct intelligent interviews, and build your team faster.
- **Getting Started**: [Recruiter Onboarding](recruiter-guide/getting-started.md)
- **Key Features**: Job Posting, Candidate Discovery, Shortlisting, Live Interviews

### **Mentors**
Guide developers through their career journey and help build the next generation of talent.
- **Getting Started**: [Mentor Program Overview](mentor-guide/mentor-program.md)
- **Key Features**: Eligibility Verification, Session Management, Progress Tracking

### **Admins**
Maintain platform integrity, moderate content, and ensure a safe, professional environment.
- **Getting Started**: [Admin Dashboard](admin-guide/dashboard.md)
- **Key Features**: Moderation, Content Review, User Management

---

## 4. References

### GitHub Repositories (Open Source)
- **Main Platform Repository**: [talenthium/platform](https://github.com/talenthium/platform) - Complete source code for all microservices and frontend
- **Documentation Repository**: [talenthium/docs](https://github.com/talenthium/docs) - All documentation files, guides, and tutorials
- **API Specifications**: [talenthium/api-specs](https://github.com/talenthium/api-specs) - OpenAPI/Swagger specifications for all endpoints

### Project Documentation
- [Full Implementation Commits](https://github.com/talenthium/platform/commits/main) - View every feature implementation in commit history
- [Feature Branches](https://github.com/talenthium/platform/branches) - Development branches for each major feature
- [Release Notes](https://github.com/talenthium/platform/releases) - Version history and changelog
- [Contributing Guide](https://github.com/talenthium/platform/blob/main/CONTRIBUTING.md) - How to contribute to the project

### Complete Documentation
- [API Reference](./architecture/api.md) - All 25+ endpoints with curl examples and response formats
- [System Architecture](./architecture/overview.md) - Microservices design, data flows, technology choices
- [Tech Stack Details](./architecture/tech-stack.md) - Technology breakdown with versions and performance specs
- [Installation Guide](./getting-started/installation.md) - How to set up locally with Docker or manually
- [User Roles & Permissions](./platform/users-roles.md) - Detailed permission matrix for all roles
- [Use Cases](./platform/use-cases.md) - 13 detailed user journeys with step-by-step flows

---

## Quick Navigation

=== "For Developers"
    - [Registration & Getting Started](developer-guide/registration.md)
    - [Adding and Deploying Projects](developer-guide/projects.md)
    - [Building Your Portfolio](developer-guide/portfolio.md)
    - [Applying for Jobs](developer-guide/job-applications.md)
    - [Preparing for Interviews](developer-guide/mock-interviews.md)
    - [Pair Programming Guide](developer-guide/pair-programming.md)
    - [Mentorship Opportunities](developer-guide/mentorship.md)

=== "For Recruiters"
    - [Getting Started](recruiter-guide/getting-started.md)
    - [Posting Jobs](recruiter-guide/job-postings.md)
    - [Finding Top Talent](recruiter-guide/candidate-discovery.md)
    - [Shortlisting Candidates](recruiter-guide/shortlisting.md)
    - [Conducting Interviews](recruiter-guide/interview-management.md)

=== "For Mentors"
    - [Mentor Program Overview](mentor-guide/mentor-program.md)
    - [Eligibility Requirements](mentor-guide/eligibility.md)
    - [Managing Mentorship Sessions](mentor-guide/sessions.md)

=== "For Admins"
    - [Admin Dashboard](admin-guide/dashboard.md)
    - [User Moderation](admin-guide/moderation.md)
    - [Content Management](admin-guide/content-management.md)

---

## Getting Help

!!! tip "Need Help?"
    - Check the [FAQ](faq.md) for common questions and detailed answers
    - Review role-specific guides for comprehensive tutorials
    - Visit our community forums (coming soon)
    - Contact support at support@talenthium.com
    - Open an issue on [GitHub](https://github.com/talenthium/platform/issues)

---

## Platform Values

- **Authenticity** - Real work, real skills, real growth
- **Accessibility** - Everyone deserves equal opportunity
- **Transparency** - Clear processes and fair evaluation
- **Community** - Growing together, learning from each other
- **Excellence** - Continuous improvement and quality
