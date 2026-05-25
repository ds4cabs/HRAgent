# HRAgent

## 1. Mission
HRAgent is the AI copilot for human resources. It assists recruiting, screens resumes, runs onboarding workflows, matches interns to teams, supports employee training, and powers talent analytics. Talent is the limiting resource for AI-native pharma; HRAgent makes acquiring, onboarding, and growing it dramatically faster.

## 2. Enterprise Area
- Area: Human Resources
- Primary users: Recruiters, HRBPs, L&D, hiring managers
- Business function: Talent acquisition, development, and analytics
- AI agent type: HR workflow + analytics agent

## 3. Problem Statement
Recruiting and onboarding are bottlenecked by manual screening, scheduling, and orientation work. HRAgent automates the rote, surfaces the signal, and gives HRBPs analytics instead of spreadsheets.

## 4. Target Users
- Primary user: Recruiters and HR business partners
- Secondary users: Hiring managers, L&D, employees navigating internal processes
- Human decision owner: Head of People / CHRO

## 5. Core Agent Capabilities
- Resume screening and ranked candidate shortlists
- Recruiting workflow automation (scheduling, follow-up)
- Onboarding copilot with role-tailored guidance
- Intern matching to teams and projects
- Talent analytics and organizational knowledge transfer

## 6. Example Use Cases
1. Shortlist candidates for an open ML engineer role with rationale.
2. Drive an onboarding plan for a new translational scientist.
3. Match incoming interns to repos based on skills and interests.

## 7. System Architecture
Integrates with ATS, HRIS, and L&D platforms; reasoning chains produce HR-ready outputs; sensitive data flows are tightly permissioned through OpenCore.

```text
User Interface
   ↓
Agent Orchestrator
   ↓
Tools / APIs / Databases
   ↓
Memory / RAG Layer
   ↓
Evaluation & Logging
```
