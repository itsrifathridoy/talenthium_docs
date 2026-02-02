# Users & Roles

Talenthium is designed to serve four primary user roles, each with specific capabilities and responsibilities on the platform.

## User Role Overview

```mermaid
graph TB
    A[Anonymous Users]
    B[Registered Developers]
    C[Recruiters]
    D[Mentors]
    E[Admin Users]
    
    A -->|Register| B
    A -->|Register| C
    B -->|Become Eligible| D
    
    style A fill:#e1f5ff
    style B fill:#e8f5e9
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#ffebee
```

## Anonymous Users

### Overview
Anonymous users have limited read-only access to explore the platform before registration.

### Capabilities
- Browse publicly available developer portfolios
- View featured projects and showcases
- Explore job listings (limited information)
- View mentor highlights and profiles
- Register as Developer or Recruiter

### Access Restrictions
- ❌ Cannot apply for jobs
- ❌ Cannot post jobs or projects
- ❌ Cannot access private portfolios
- ❌ Cannot contact other users
- ❌ Cannot participate in interviews

### Next Steps
Register as a [Developer](#registered-developers) or [Recruiter](#recruiters)

---

## Registered Developers

### Overview
Registered developers are the core users of Talenthium. They build their careers through skill demonstration, community engagement, and professional growth.

### Core Capabilities

#### Portfolio & Projects
- ✅ Create and manage developer profiles
- ✅ Add GitHub repositories as projects
- ✅ Deploy projects live with Docker support
- ✅ Track project metrics and analytics
- ✅ Showcase contributions and commits
- ✅ Auto-update portfolio from GitHub activity

#### Job Applications
- ✅ Browse all available job listings
- ✅ Apply to jobs in one click
- ✅ Application includes live portfolio and projects
- ✅ Track application status
- ✅ Receive personalized job recommendations
- ✅ Set job preferences and alerts

#### Interviews & Practice
- ✅ Participate in AI-powered mock interviews
- ✅ Schedule live technical interviews
- ✅ Access integrated IDE for coding
- ✅ Use whiteboard for problem-solving
- ✅ Receive automated performance feedback
- ✅ Review interview recordings

#### Collaboration
- ✅ Initiate pair programming sessions
- ✅ Code in real-time with peers
- ✅ Share terminal and code editor
- ✅ Communicate via chat or voice
- ✅ Schedule collaborative sessions

#### Mentorship
- ✅ Request mentorship from qualified mentors
- ✅ Schedule one-on-one sessions
- ✅ Share work for feedback
- ✅ Access learning resources
- ✅ Track growth and progress
- ✅ Transition to mentor role (when eligible)

### Profile Structure

```yaml
profile:
  personal:
    name: string
    email: string
    avatar: image
    bio: text
  professional:
    title: string
    experience_years: number
    tech_stack: array
    skills: array
    location: string
  verification:
    email_verified: boolean
    github_connected: boolean
    phone_verified: boolean
```

### Activity Metrics
- Commits tracked from GitHub
- Projects deployed
- Interview scores
- Peer ratings
- Mentorship engagement
- Community contributions

### Eligibility for Mentor Role
Developers can become mentors by meeting:
- Minimum 3+ high-quality deployed projects
- Minimum 2+ years coding experience
- Positive peer reviews (4.5+ stars)
- Completed 5+ successful interviews
- 50+ GitHub contributions (last 6 months)
- Community engagement score > 80%

---

## Recruiters

### Overview
Recruiters use Talenthium to discover, assess, and hire skilled developers through intelligent filtering and direct interaction.

### Core Capabilities

#### Company Profile
- ✅ Create and maintain company profile
- ✅ Add team members with different roles
- ✅ Manage company branding
- ✅ Set up hiring workflows
- ✅ Configure notification preferences

#### Job Management
- ✅ Post job and internship listings
- ✅ Edit and close job postings
- ✅ Set application deadlines
- ✅ Define required skills and experience
- ✅ View application analytics
- ✅ Archive job postings

#### Talent Discovery
- ✅ Search developer profiles with filters
- ✅ View portfolio and projects
- ✅ Check GitHub contribution history
- ✅ Review interview performance
- ✅ Receive AI-powered recommendations
- ✅ Compare candidates side-by-side

#### Application Management
- ✅ View all applications in pipeline
- ✅ Sort by AI ranking (skill match)
- ✅ Add notes and comments
- ✅ Move candidates between stages
- ✅ Send rejection letters
- ✅ Export candidate data

#### Interview Scheduling
- ✅ Schedule AI-powered interviews
- ✅ Set custom questions
- ✅ Configure evaluation criteria
- ✅ Schedule live technical interviews
- ✅ Record sessions (with consent)
- ✅ Get performance reports

#### Analytics & Reporting
- ✅ Track hiring pipeline metrics
- ✅ View time-to-hire statistics
- ✅ Export reports
- ✅ Analyze candidate performance
- ✅ Get hiring insights
- ✅ Track budget utilization

### Dashboard View

```
┌─────────────────────────────────────┐
│        Recruiter Dashboard          │
├─────────────────────────────────────┤
│ Active Jobs      │    12             │
│ Total Apps       │   342             │
│ Interviews       │    28             │
│ Offers Sent      │     5             │
├─────────────────────────────────────┤
│ Recent Applications (Top 5)          │
├─────────────────────────────────────┤
│ • John Doe (90% match)              │
│ • Jane Smith (87% match)            │
│ • Alex Johnson (85% match)          │
│ ...more                             │
└─────────────────────────────────────┘
```

### Access Permissions
- Verified company representatives only
- Role-based access within team
- Audit logs for all actions
- Data encryption in transit and at rest

---

## Mentors

### Overview
Mentors are experienced developers who guide and support others in their career journey. Mentor status is earned through excellence on the platform.

### Unique Characteristics
- Upgraded from Developer status
- Community-vetted through admin review
- Subject to higher conduct standards
- Eligible for special recognition

### Core Capabilities

#### Mentorship Management
- ✅ Receive mentorship requests from developers
- ✅ Review mentee profiles and portfolios
- ✅ Accept or decline requests
- ✅ Schedule regular sessions
- ✅ View mentee activity and progress
- ✅ Maintain mentee list

#### Code Review & Feedback
- ✅ Review mentee code and projects
- ✅ Provide detailed feedback
- ✅ Suggest improvements
- ✅ Share best practices
- ✅ Approve or request changes
- ✅ Track review history

#### Session Management
- ✅ Schedule 1-on-1 sessions
- ✅ Conduct group workshops
- ✅ Share screen for demonstrations
- ✅ Record sessions (if mentee agrees)
- ✅ Access session analytics
- ✅ Create session notes

#### Resource Sharing
- ✅ Share learning materials
- ✅ Recommend courses
- ✅ Suggest projects
- ✅ Share technical articles
- ✅ Create custom guides
- ✅ Point to documentation

#### Recognition & Rewards
- ✅ Earn mentor badges
- ✅ Get featured in mentors list
- ✅ Receive community recognition
- ✅ Access exclusive mentor tools
- ✅ Participate in mentor council
- ✅ Influence platform development

### Mentor Profile

```yaml
mentor_profile:
  expertise_areas:
    - language: string
    - framework: string
    - domain: string
  experience:
    years: number
    projects_deployed: number
    interview_rating: float
  mentorship:
    current_mentees: number
    sessions_conducted: number
    avg_rating: float
  recognition:
    badges: array
    achievements: array
    featured: boolean
```

### Responsibilities
- Provide constructive, timely feedback
- Maintain professional conduct
- Protect mentee confidentiality
- Respect platform guidelines
- Support platform community
- Contribute to quality standards

---

## Admin Users

### Overview
Admin users maintain platform integrity, security, and community standards. They have elevated access for moderation and oversight.

### Core Capabilities

#### User Management
- ✅ Review user registrations
- ✅ Verify recruiter organizations
- ✅ Approve mentor applications
- ✅ Monitor user behavior
- ✅ Suspend accounts for violations
- ✅ Restore accounts
- ✅ Reset user credentials

#### Content Moderation
- ✅ Review flagged projects
- ✅ Remove inappropriate content
- ✅ Review reported comments/messages
- ✅ Take action on violations
- ✅ View moderation history
- ✅ Create content guidelines

#### Platform Monitoring
- ✅ View system health metrics
- ✅ Monitor service status
- ✅ Check error logs
- ✅ Analyze performance
- ✅ View traffic analytics
- ✅ Generate reports

#### Policy Enforcement
- ✅ Implement community guidelines
- ✅ Send warnings to users
- ✅ Apply temporary restrictions
- ✅ Enforce behavior standards
- ✅ Maintain audit logs
- ✅ Document actions

#### Analytics & Insights
- ✅ View platform statistics
- ✅ Analyze user growth
- ✅ Monitor job trends
- ✅ Assess platform health
- ✅ Generate reports
- ✅ Make data-driven decisions

### Responsibilities
- Maintain platform security
- Enforce community standards
- Protect user privacy
- Ensure fair policies
- Keep detailed audit trails
- Support all users fairly

---

## Role Comparison Matrix

| Feature | Anonymous | Developer | Recruiter | Mentor | Admin |
|---------|-----------|-----------|-----------|--------|-------|
| **View Public Profiles** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Create Portfolio** | ❌ | ✅ | ❌ | ✅ | ❌ |
| **Deploy Projects** | ❌ | ✅ | ❌ | ✅ | ❌ |
| **Apply for Jobs** | ❌ | ✅ | ❌ | ✅ | ❌ |
| **Post Jobs** | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Search Talent** | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Mentor Others** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Approve Mentors** | ❌ | ❌ | ❌ | ❌ | ✅ |
| **Moderate Users** | ❌ | ❌ | ❌ | ❌ | ✅ |
| **View Analytics** | ❌ | Limited | ✅ | ✅ | ✅ |

---

## Next Steps

- [Explore Use Cases](use-cases.md)
- [Developer Registration Guide](../developer-guide/registration.md)
- [Recruiter Setup Guide](../recruiter-guide/getting-started.md)
- [Mentor Program Details](../mentor-guide/mentor-program.md)
