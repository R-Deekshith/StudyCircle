# StudyCircle

**Learn together. Grow together.**

StudyCircle is a student-focused academic collaboration platform. It is intended to give college students one place to find subject communities, discuss academic topics, share learning resources, work with classmates and organise study activities.

## The problem

Students may use separate applications for discussions, notes, group chats, project coordination and study planning. This can scatter academic information across different places and make it harder to find resources or keep group work organised.

StudyCircle aims to bring these activities into one organised platform.

**Evidence status:** This is the project's current problem hypothesis. It has not yet been validated through student interviews or a survey. The problem, frequency and impact must be checked with intended users before treating them as research findings.

## Intended users

College students. The initial audience is students from the project owner's college, but the account design does not require a college email address. Email verification is required; college-email verification is not.

## Project features

The overall project plan includes these ten feature areas:

1. Student accounts and profiles
2. Subject-based communities
3. Academic discussions
4. Questions and answers
5. Notes and resource sharing
6. Group project collaboration
7. Task and assignment management
8. Study group scheduling
9. Notifications
10. Personal academic dashboard

The first release is deliberately narrower than the full project vision. See [requirements](docs/REQUIREMENTS.md) and the [roadmap](docs/ROADMAP.md) for the proposed release boundary and deferred work.

## Project constraints

- Target operating cost: ₹0 per month.
- Prefer technologies the project owner already knows: HTML, CSS, JavaScript, basic React, Node.js, Express.js, PostgreSQL and Prisma.
- Do not assume a free tier is unlimited or suitable for dependable production use.
- Protect private-group, community-only and private-resource data on the server.
- Do not claim that planned features are implemented or tested.

## Project status

**Planning and documentation.** The repository currently contains the project foundation documents. The StudyCircle application has not been implemented or tested.

## Start here

1. Read [requirements](docs/REQUIREMENTS.md) for actors, functional requirements, quality targets and scope.
2. Read [technology choices](docs/TECH_STACK.md) for researched alternatives, free-tier limits and proposed selections.
3. Read [architecture and data](docs/ARCHITECTURE.md) for request flows, permissions, data entities and user journeys.
4. Read [engineering practices](docs/BEST_PRACTICES.md) before implementation.
5. Read [AI context](AI_CONTEXT.md) and [agent instructions](AGENTS.md) before asking a coding assistant to work on the project.
6. Review [decisions](docs/DECISIONS.md) and [progress](docs/PROGRESS.md) to distinguish accepted constraints, proposals and unfinished work.

## Repository structure

```text
StudyCircle/
├── README.md
├── AI_CONTEXT.md
├── AGENTS.md
└── docs/
    ├── REQUIREMENTS.md
    ├── ARCHITECTURE.md
    ├── TECH_STACK.md
    ├── BEST_PRACTICES.md
    ├── ROADMAP.md
    ├── DECISIONS.md
    └── PROGRESS.md
```

## Step 21 local commit

The college guide asks for a reviewed set of ten Markdown files and a **local Git commit**. A GitHub commit is not a substitute for checking the local working tree and staged file list. In a fresh local project folder containing these files, review the list and commit only the ten documents:

```sh
git init
git add README.md AI_CONTEXT.md AGENTS.md docs/*.md
git status
git diff --cached
git commit -m "Document StudyCircle project foundation"
git log -1 --oneline
```

Stop before committing if the staged list contains anything other than the ten intended Markdown files. If the folder is already a Git repository, do not run `git init` again.

## Documentation status

These documents are a planning baseline, not proof of a working application. Requirements marked **proposed** need owner review. Technology limits were checked against official provider documentation on 28 December 2026 and must be rechecked before deployment because free plans can change.
