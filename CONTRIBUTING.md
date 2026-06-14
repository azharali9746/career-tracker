# Contributing to Career Tracker

Thank you for your interest in contributing! This guide outlines how to set up the project, the branch naming convention, and the pull request process.

---

## Prerequisites

- Node.js ≥ 18 and npm ≥ 9
- MongoDB (local install or [MongoDB Atlas](https://cloud.mongodb.com/))
- API keys — see `server/.env.example` for the full list

---

## Local Setup

```bash
# 1. Fork and clone the repository
git clone https://github.com/<your-username>/careertrackerSTABLE.git
cd careertrackerSTABLE

# 2. Install frontend dependencies
npm install

# 3. Install backend dependencies
cd server && npm install && cd ..

# 4. Configure environment
cp server/.env.example server/.env
# Open server/.env and fill in all required API keys

# 5. Start development servers
# Windows: double-click start_dev.bat
# OR manually:
# Terminal 1 — backend
cd server && npm run dev
# Terminal 2 — frontend (from project root)
npm run dev
```

Frontend: http://localhost:5173 | API: http://localhost:5000/api

---

## Branch Naming Convention

| Type | Pattern | Example |
|------|---------|---------|
| New feature | `feature/<short-description>` | `feature/resume-pdf-export` |
| Bug fix | `fix/<short-description>` | `fix/job-match-cache` |
| Documentation | `docs/<short-description>` | `docs/update-api-reference` |
| Chore / config | `chore/<short-description>` | `chore/update-gitignore` |
| Hotfix | `hotfix/<short-description>` | `hotfix/auth-token-expiry` |

---

## Pull Request Checklist

Before opening a PR, confirm the following:

- [ ] Branch is up to date with `main` (`git pull origin main`)
- [ ] Feature or fix is covered by the relevant test file (if applicable)
- [ ] No secrets, API keys, `.env` files, or user uploads are committed
- [ ] Code lints cleanly (`npm run lint` from project root)
- [ ] The `server/.env.example` is updated if you added any new environment variables
- [ ] PR description clearly states **what changed** and **why**

---

## Security

- **Never commit `.env`, `.env.production`, or any file containing real API keys.**
- If you accidentally commit secrets, rotate them immediately on the provider dashboard before doing anything else.
- User-uploaded files in `uploads/` contain PII — these are gitignored and must never be committed.

---

## Code Style

- Frontend: ESLint config is at the project root (`eslint.config.js`)
- Backend: ES Modules (`import`/`export`) — do not use `require()`
- All server routes must use the `authMiddleware` from `server/middleware/authMiddleware.js`

---

## Questions?

Open a GitHub Issue and tag it with the appropriate label (`bug`, `enhancement`, `documentation`, `question`).
