# GenAI-ViP / PaVIAGen — backend

Node.js/Express API with Socket.IO real-time messaging, JWT authentication, SQLite persistence via Sequelize, and OpenAI integration. This repository is an October 2026 pre-Study-5 source snapshot with 10 evaluator scenarios and the voice module. It excludes the later Study 5 implementation.

## Local installation: text-based GenAI-ViP

**Requirements:** Node.js 22.x, npm, an OpenAI API key for live responses, and a local terminal.

```bash
npm ci
```

Create the directory `storage/` in the repository root. Copy `.env.template` to `.env` and edit the following values. Generate a private JWT secret with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`:

```ini
PORT=3000
NODE_ENV=development
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=7d
OPENAI_API_KEY=replace_with_your_own_api_key
```

The Study 5 module is **not included** in this archived source snapshot. Voice functions require additional media-specific settings and a compatible OpenAI account.

Start the server:

```bash
npm run dev
# alternatively: npm start
```

The default API base is `http://localhost:3000/api/v1`; Socket.IO shares port 3000. The default SQLite file is `storage/database.sqlite`. Do not copy historical/private SQLite databases into the public build.

## Create local accounts

General self-registration (API `/api/v1/auth/register`) creates only a `user` role. Privileged evaluator and administrator accounts must be created through an authorized admin flow or the supplied local script:

```bash
node src/scripts/createUser.js --email student@example.test --username student_demo --role user
node src/scripts/createUser.js --email evaluator@example.test --username evaluator_demo --role evaluator
node src/scripts/createUser.js --email admin@example.test --username admin_demo --role admin
```

The script prompts for a password when `PAVIAGEN_NEW_USER_PASSWORD` is not set. Run these commands using demonstration accounts only. Never commit passwords or `.env` files.

## Main endpoints

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/v1/auth/register` | Create ordinary user account |
| `POST` | `/api/v1/auth/login` | Authenticate and obtain JWT |
| `GET` | `/api/v1/auth/profile` | Authenticated profile |
| `GET`, `POST` | `/api/v1/chat/conversations` | List/create text conversations |
| `GET` | `/api/v1/chat/conversations/:conversationId` | Read conversation |
| `POST` | `/api/v1/chat/conversations/:conversationId/messages` | Send a new message |
| `GET` | `/api/v1/evaluator/consent` | Read evaluator consent |
| `POST` | `/api/v1/evaluator/attempts` | Start evaluation attempt |

Most application APIs require `Authorization: Bearer <JWT>`. For additional routes see `API_README.md` and `src/routes/`.

## Evaluator workflow and tests

The expert-evaluator interface supports 10 synthetic smoking-cessation personas, consent/profile forms, individual dialogue sessions, session questionnaires, and an overall evaluation.

```bash
node test_evaluator_study.js
```

The developer reported 118/118 evaluator checks passed in a separate study verification. A post-release live OpenAI API smoke test of the published v1.0.0 source is documented in [VERIFICATION_v1.0.0.md](VERIFICATION_v1.0.0.md). The separate `test_chatbot_prompts.js` was designed for an earlier 15-scenario set and is **not** a passing regression suite for the current 10 personas. Neither script constitutes a live OpenAI end-to-end validation.

## Important release cautions

- **Do not push the supplied `.git` history:** historical SQLite objects include account and conversation data. Use a new sanitized repository history.
- No genuine `.env`, personal data, participant transcripts, audio or exports in the release.
- This public-source preparation removes the JWT fallback and implements conversation-ownership checks for Socket.IO auxiliary rooms. Independent penetration testing and comprehensive end-to-end validation are not claimed; only the documented post-release live text-chat smoke test was performed.
- Verify the behavior and retention of SQLite soft-deletion and external AI processing before collecting research data.
- The software rights holder authorized public distribution of the released source code under the **MIT License** (see `LICENSE`). Separately licensed third-party assets, if any, remain governed by their own license terms.

### Post-release functional verification (December 2026)

The published `v1.0.0` frontend and backend tags were verified after release in a clean GitHub Actions environment (Ubuntu, Node.js 22, `npm ci`). Verification included a frontend production build with TypeScript checking, backend start-up using an isolated SQLite database, authenticated text-chat, and a three-turn interaction with the **live OpenAI API** (model `gpt-4o-2024-08-06` as returned by the API), including message persistence and retrieval. The [complete verification report](VERIFICATION_v1.0.0.md) contains exact commit identifiers, the public [successful live workflow](https://github.com/andreidr1/GenAI-ViP-v1.0.0-verification/actions/runs/47567772694), the test dialogue, and limits.

This was a **post-release functional smoke test**, separate from the July–August 2026 research deployment. It does not evaluate dialogue quality, educational effectiveness, interactive browser rendering, or performance at scale.

**Known limitation:** if the associated OpenAI account has exhausted its billing credit, this version may display a generic rate-limit message rather than the more specific insufficient-quota message. This does not affect a normally funded API account.


## Source provenance

This public v1.0.0 distribution is a clean export of backend source commit `ce163c6` (10 October 2026), with release-only security/configuration patches. The original private Git history is **not** distributed because it contains sensitive SQLite objects. The associated frontend source snapshot is commit `d270a4e` (10 October 2026). The research collection itself used earlier commits (`16342c0` backend and `a6401d3` frontend).
