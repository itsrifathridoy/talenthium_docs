# FAQ - Frequently Asked Questions

Find answers to common questions about Talenthium.

## General Questions

### What is Talenthium?

Talenthium is a modern talent platform that bridges developers, recruiters, and mentors. Unlike traditional hiring platforms, Talenthium focuses on real skill demonstration through live projects, GitHub activity, and interactive interviews.

### Is Talenthium free to use?

**For Developers**: Completely free! Create account, add projects, apply for jobs, all at no cost.

**For Recruiters**: Freemium model
- Free: Post 2 jobs/month, view basic profiles
- Premium: Unlimited postings, AI ranking, advanced analytics
- Enterprise: Custom solutions, dedicated support

**For Mentors**: Free! Earn badges and recognition.

### How does Talenthium differ from LinkedIn?

| Aspect | Talenthium | LinkedIn |
|--------|-----------|----------|
| **Focus** | Real skill demonstration | Professional network |
| **Projects** | Deploy and showcase live | Just descriptions |
| **Interviews** | AI-powered mock interviews | None |
| **Pair Programming** | Built-in real-time coding | Not available |
| **Mentorship** | Integrated program | Informal |
| **Job Matching** | AI-powered skill matching | Keyword search |

### Which countries/regions are supported?

Currently supported:
- 🌍 **US, Canada, UK, Europe** - Full support
- 🌍 **India, Asia-Pacific** - Full support
- 🌍 **Other regions** - Limited features

Check your region during signup for specific details.

---

## Account & Registration

### How do I sign up?

1. Visit [talenthium.com](https://talenthium.com)
2. Click "Sign Up"
3. Choose your role (Developer/Recruiter)
4. Fill in your details
5. Verify your email
6. Complete your profile

**Detailed guide**: [Developer Registration](developer-guide/registration.md)

### Can I have both Developer and Recruiter accounts?

Not with same email. Options:
- Use different email addresses
- Contact support to convert your account
- Manage team members if you're a recruiter

### How do I verify my email?

Click the link in the verification email sent after signup. Check spam folder if not in inbox. Can resend from settings if needed.

### How do I change my password?

1. Go to **Settings → Account → Change Password**
2. Enter current password
3. Enter new password (twice)
4. Click "Update Password"

### How do I delete my account?

1. Go to **Settings → Account → Delete Account**
2. Read the consequences
3. Enter your password to confirm
4. Account marked for deletion (30-day grace period)
5. Account permanently deleted after 30 days

---

## Profile & Privacy

### Can I make my profile private?

Yes! Go to **Settings → Privacy → Profile Visibility** and select "Private". Recruiters won't see your profile, but you can still apply to jobs.

### Will my email address be visible?

Only if you enable it in **Settings → Privacy → Email Visibility**. Default is private.

### How do I add my resume/CV?

1. Go to **Profile → Documents**
2. Click "Upload Resume"
3. Upload PDF file
4. Set as primary resume
5. Recruiters can see it when you apply

### Can I upload a portfolio?

Yes! You can:
- **Link external site**: Add portfolio URL in profile
- **Showcase projects**: Deploy projects on Talenthium (best option)
- **Share GitHub**: Link your GitHub account

### How do I update my GitHub connection?

1. Go to **Settings → Integrations → GitHub**
2. Click "Manage"
3. Update permissions if needed
4. Click "Re-authorize" if expired

---

## Projects & Deployment

### How do I add a project?

1. Go to **Projects → Add Project**
2. Choose:
   - **Import from GitHub** (recommended)
   - **Create from scratch**
3. Fill in details
4. Click "Save"

**Detailed guide**: [Project Management](developer-guide/projects.md)

### How does GitHub import work?

When you import a GitHub repo, Talenthium automatically fetches:
- Repository name & description
- Tech stack (detected from files)
- Contributors
- Commit history
- README content
- Stars & forks

You can then add more details like tags, custom descriptions, and images.

### What's the deployment process?

1. Click "Deploy" on project
2. System analyzes project
3. Displays configuration options
4. You confirm settings
5. System builds Docker image
6. Deploys to container platform
7. Generates live URL (2-5 minutes total)

### Can I deploy non-Docker projects?

Yes! Talenthium can:
- Auto-detect Docker support
- Create Dockerfile if missing
- Support common frameworks (React, Django, Flask, etc.)
- Use pre-built templates for popular projects

### How long does deployment take?

Usually **2-5 minutes** including:
- Docker image building (1-2 min)
- Security scanning (1 min)
- Container deployment (1-2 min)

### Can I have multiple deployments?

Yes! You can deploy:
- Different versions of same project
- Different branches
- Multiple projects simultaneously

### Is there a limit on deployment size?

Limits per deployment:
- **Storage**: 10GB
- **Memory**: 4GB
- **CPU**: 2 cores
- **Bandwidth**: Unlimited

Contact support for higher limits.

### Can I take down a deployment?

Yes, anytime:
1. Go to **Project → Deployment**
2. Click **"Shut Down"**
3. Confirm
4. Deployment removed (URL no longer accessible)

### How are deployments priced?

**For free tier developers**: Limited deployments per month
**For premium**: Unlimited deployments
Contact for pricing details.

---

## Job Applications

### How do I apply for a job?

1. Browse **Jobs** section
2. Find job you're interested in
3. Click "Apply"
4. System auto-fills your profile data
5. Add optional cover letter
6. Review and submit

Application takes < 1 minute!

### What information is included in my application?

Auto-included:
- ✓ Your profile
- ✓ Deployed projects (with links)
- ✓ GitHub profile
- ✓ Tech stack
- ✓ Interview scores
- ✓ Peer ratings

### Can I withdraw an application?

Yes!
1. Go to **Applications**
2. Find the job
3. Click **"Withdraw"**
4. Confirm withdrawal

Your profile remains visible to recruiter, but application is removed.

### Can I apply to same job twice?

No, you can only apply once. If rejected and job reposted, you can apply again.

### How do I track my applications?

Go to **Applications → Dashboard**:
- See all applications
- Track status (Applied/Reviewing/Shortlisted/Interviewed/Rejected)
- View recruiter messages
- Access interview details

### What does "Under Review" mean?

Recruiter is evaluating your application. They might:
- Schedule AI interview next
- Reject if not matching
- Skip to live interview
- Contact you with questions

### Why was I rejected?

Recruiters don't always provide reasons, but you can:
1. Check AI match score (if provided)
2. Review job requirements
3. Compare with your skills
4. Improve weak areas
5. Reapply to similar jobs

---

## Interviews

### What is a mock interview?

AI-powered practice interview where:
- System asks technical questions
- You solve problems in code editor
- AI evaluates your solution
- You get detailed feedback

**Great for practicing before real interviews!**

### How do I start a mock interview?

1. Go to **Dashboard → Practice**
2. Click **"Start Mock Interview"**
3. Select topic and difficulty
4. Start solving problems
5. Get feedback after completion

### What topics are covered?

- **Coding**: Algorithms, data structures
- **System Design**: Architecture, scalability
- **Behavioral**: Communication, problem-solving
- **Problem-Solving**: Logical thinking

### How are mock interviews evaluated?

System evaluates on:
- Correctness (does it work?)
- Efficiency (time/space complexity)
- Code quality (readability, best practices)
- Communication (explanation clarity)
- Problem-solving approach

### What happens in a live interview?

Real-time session with recruiter:
- 45-90 minute duration
- Share code editor
- Shared whiteboard
- Video + audio
- Real technical problem to solve
- Recruiter observes your thought process

### How do I prepare for live interviews?

1. **Practice**: Take mock interviews (3-5 times)
2. **Review**: Study common interview questions
3. **Test**: Ensure good internet connection
4. **Prepare**: Have questions ready
5. **Rest**: Get good sleep before interview

### Can I request interview reschedule?

Yes, usually:
1. Contact recruiter via message
2. Explain reason
3. Suggest alternative time
4. Recruiter confirms

Reschedule at least 24h before interview.

### What if I miss an interview?

Contact recruiter immediately:
- Apologize
- Explain reason
- Request reschedule
- Many recruiters will reschedule once

Multiple no-shows may affect future opportunities.

---

## Mentorship

### How do I request a mentor?

1. Go to **Mentorship → Find Mentors**
2. Filter by expertise
3. Review mentor profiles
4. Click **"Request Mentorship"**
5. Write request message
6. Submit request

### How are mentors selected?

Mentors are experienced developers who:
- Have 3+ deployed projects
- Rating ≥ 4.5/5
- Active community member
- Passed admin verification
- Meet platform standards

### What happens after I request?

1. Mentor gets notification
2. Mentor reviews your profile (24-48h)
3. Mentor accepts or declines
4. If accepted:
   - First session scheduled
   - Chat channel opened
   - Tools enabled

### Can I have multiple mentors?

Yes! You can request mentorship from different mentors for different topics.

### What will a mentor help with?

- Code reviews
- Project feedback
- Career guidance
- Interview preparation
- Skill development
- Confidence building

### How often do we meet?

Negotiated with mentor:
- Weekly sessions (typical)
- Bi-weekly
- Monthly
- As-needed

### Can I end mentorship?

Yes, anytime:
1. Go to **Mentorship**
2. Click mentor name
3. Select **"End Mentorship"**
4. Confirm

---

## Pair Programming

### What is pair programming on Talenthium?

Real-time collaborative coding where:
- Two developers share code editor
- Share terminal
- Can see each other's changes in real-time
- Communicate via chat or voice
- Solve problems together

### How do I start a session?

1. Go to **Collaborate → Pair Programming**
2. Click **"Start Session"**
3. Search for developer
4. Send invitation
5. Developer accepts
6. Session starts (2-5 min)

### Can I schedule sessions in advance?

Yes!
1. Go to **Calendar**
2. Click **"Schedule"**
3. Pick date/time
4. Select developer
5. Send invitation

### What equipment do I need?

- Computer with decent processor
- 4GB+ RAM
- Stable internet (broadband recommended)
- Mic + headphones (for voice)
- Optional: Webcam (for video)

### Can we record sessions?

Yes, with both participants' consent:
1. Before starting, request permission
2. Both must agree
3. System records session
4. Both can download recording

### What if connection drops?

No problem:
- Session pauses
- Try reconnecting
- If can't reconnect, session ends
- Code is saved
- Can start new session anytime

---

## Technical Support

### How do I contact support?

Email: **support@talenthium.com**

Support hours: Monday-Friday, 9am-6pm UTC
Response time: Usually within 24 hours

### How do I report a bug?

1. Go to **Help → Report Bug**
2. Describe the issue
3. Upload screenshots if helpful
4. Our team investigates and fixes

### What if I'm having login issues?

1. Check email spelling
2. Try "Forgot Password"
3. Clear browser cache
4. Try different browser
5. Contact support if still issues

### Can I export my data?

Yes!
1. Go to **Settings → Data & Privacy**
2. Click **"Request Data Export"**
3. Receive data in 48 hours
4. Download your complete profile data

---

## Best Practices

### For Job Search Success

✅ **Do:**
- Keep profile updated with recent projects
- Apply within first 24 hours of job posting
- Customize cover letter for each application
- Practice mock interviews before applying
- Follow up if no response after 1 week

❌ **Don't:**
- Apply to jobs that don't match your skills
- Submit sloppy or incomplete applications
- Ignore interview invitations
- Miss scheduled interviews without notice
- Be dishonest in your profile or applications

### For Standing Out

1. **Deploy quality projects** - 3+ well-documented projects
2. **Keep active on GitHub** - Regular commits
3. **Get good peer ratings** - Help others in community
4. **Excel in interviews** - High mock interview scores
5. **Build a portfolio** - Describe your work well
6. **Engage with community** - Participate, help others

---

## Still Have Questions?

- 📚 [Check Documentation](getting-started/overview.md)
- 💬 Chat with support in platform
- 📧 Email: support@talenthium.com
- 🐛 Report bugs: Help → Report Bug
- 💡 Feature requests: Help → Suggest Feature

**We're here to help! 🚀**
