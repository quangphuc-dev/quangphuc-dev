# Hi, I'm Lê Quang Phúc

**Software engineering student · Full-stack developer · Ho Chi Minh City, Vietnam**

I build web applications with Python, FastAPI and Next.js. I'm focusing on backend engineering and system design as I work toward becoming a solution architect.

Two projects capture what I enjoy most about software engineering: turning real-world constraints into a workable schedule and keeping application state consistent across a team-built product.

## [ShiftSync](https://github.com/quangphuc-dev/auto-shift-scheduler) · Staff scheduling

How do you build a weekly roster when employees have different class schedules and some shifts are already fixed?

I built ShiftSync so employees can share their availability through a link without creating an account. Managers can lock assignments, generate a weekly roster and see which shifts still need coverage.

- **Scheduling** — Google OR-Tools CP-SAT models availability and locked assignments as constraints.
- **Architecture** — A Next.js interface calls a FastAPI backend. Redis and RQ move scheduling jobs to a background worker so the API can respond while the solver runs.
- **Delivery** — PostgreSQL stores scheduling data, Alembic manages schema changes, and Docker Compose runs the stack locally.

[Explore the scheduling logic](https://github.com/quangphuc-dev/auto-shift-scheduler/blob/main/backend/app/services/solver.py) · [Browse the backend tests](https://github.com/quangphuc-dev/auto-shift-scheduler/tree/main/backend/tests)

## [AI Talent](https://github.com/Tom-Hallo/IT_AI_Profile) · Full-stack contributor

AI Talent is a team project that helps people plan and track personalized learning roadmaps. My work focused on keeping the selected roadmap, milestone progress and supporting evidence consistent across sessions.

- [Restored saved roadmap selections](https://github.com/Tom-Hallo/IT_AI_Profile/commit/42824e8) and [updated roadmap and tracking state together](https://github.com/Tom-Hallo/IT_AI_Profile/commit/44cb59a).
- [Added PostgreSQL-backed API regression tests](https://github.com/Tom-Hallo/IT_AI_Profile/commit/74fd439) for duplicate evidence, revoked evidence and stale snapshots.
- [Integrated roadmap UI regression tests into CI](https://github.com/Tom-Hallo/IT_AI_Profile/commit/c141a59) and [updated the project handover documentation](https://github.com/Tom-Hallo/IT_AI_Profile/commit/db569a9).

[View my contributions to AI Talent](https://github.com/Tom-Hallo/IT_AI_Profile/commits?author=quangphuc-dev)

## Featured Systems

| Project | Engineering focus | Core technologies |
| --- | --- | --- |
| [**ShiftSync**](https://github.com/quangphuc-dev/auto-shift-scheduler) | Weekly shift optimization and background jobs | Next.js, FastAPI, PostgreSQL, Redis, OR-Tools |
| [**AI Talent**](https://github.com/Tom-Hallo/IT_AI_Profile) | Learning roadmap persistence and regression testing | React, FastAPI, PostgreSQL, GitHub Actions |
| [Event Management API](https://github.com/quangphuc-dev/HCMKS25CNTT5_API_Event_Management) | Event teams, task management and role-based permissions | FastAPI, SQLAlchemy, Alembic, JWT |
| [EnglishFLOW](https://github.com/quangphuc-dev/engflow_web) | Placement quizzes, study planning and simulated mentor conversations | HTML, CSS, JavaScript |
| [VoltGo Station](https://github.com/quangphuc-dev/CNTT5_IT301_Session11_miniproject-) | EV charging queues, priority rules and performance benchmarks | Python, pytest, timeit |
| [Social Network SQL](https://github.com/quangphuc-dev/miniproject_SS12) | Relational modeling, post statistics and paginated friend lists | MySQL, indexes, views, stored procedures |

## What I'm exploring

- How to recover from failed background jobs without duplicating work.
- How to measure the trade-off between scheduling speed and shift coverage.
- How to document architecture decisions so teammates can revisit them as requirements change.
