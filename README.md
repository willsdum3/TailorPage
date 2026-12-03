<p align="center"><img src="docs/logo.png" alt="TailorPage logo" width="160"></p>

# TailorPage

**Book recommendations matched to your personality, and a social space to read with people like you.**

🔗 **Live:** [thetailorpage.com](https://thetailorpage.com)

Readers take a 50-question personality assessment, get six book recommendations with a reason for each match, and can then join **Tailor Mates**, a social layer of book clubs, discussions and friends matched by personality.

## Features

### Personality assessment
- 50 questions on a 5-point Likert scale, covering 10 dimensions:
  - the Big Five: Openness, Conscientiousness, Extraversion, Agreeableness, Emotional Stability
  - plus Rational Thinking, Core Values, Lifestyle, Social Style and Self-Expression
- Results pages that break down strengths and growth areas

### Recommendations
- A catalogue of 1,000+ books across fiction and non-fiction genres
- Six recommendations per session, each with an explanation of why it fits
- Book covers and summaries from the Google Books API
- Favourites, Trending Books, Trending Authors and a Celebrity Tester page

### Tailor Mates (social)
- **Book clubs:** create public or private clubs aimed at particular personality traits and genres; invite members, assign admins, and run polls to pick the next book
- **Discussions:** threaded conversations about books and themes, with participant tracking and mute settings
- **Friends:** friend requests, personality-match scores between readers, and direct messaging
- **Notifications** for invitations, requests and new messages

## How the matching works

Recommendations come from a rule-based scoring algorithm (`project/src/utils/bookRecommendations.ts`), not a machine-learning model:

1. Each book is scored on how well its genres fit the reader's 10 trait scores, using trait-specific weightings (for example, high Openness boosts fantasy and science fiction).
2. Diversity rules stop the same author or genre repeating in one set.
3. A controlled amount of randomness keeps sessions fresh while staying relevant.
4. Books already shown are excluded from later sessions.

## Tech stack

| Area | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Lucide icons |
| Backend | Supabase: Postgres, Auth, row-level security, SQL functions (RPC) for clubs, discussions, friends and notifications |
| External APIs | Google Books API (covers and book info) |
| Deployment | Vercel; Docker multi-stage build served by Nginx |
| Tooling | ESLint; AI-assisted development with Cursor and Claude |

## Running it locally

```bash
cd project
npm install
cp env.example .env   # add your Supabase URL and anon key
npm run dev           # http://localhost:5173
```

Or with Docker, from the repository root:

```bash
docker build -t tailorpage .
docker run -d -p 3000:80 tailorpage   # http://localhost:3000
```

## Project structure

```
TailorPage/
├── project/
│   ├── src/
│   │   ├── components/   # pages and UI (quiz, results, clubs, discussions, messaging)
│   │   ├── services/     # Supabase, Google Books and Tailor Mates logic
│   │   ├── contexts/     # authentication
│   │   ├── utils/        # recommendation algorithm
│   │   └── data/         # trending books, authors, celebrity profiles
│   ├── sql/              # Supabase schema, functions, policies and fix scripts
│   └── dev-tools/        # standalone test and debug pages
├── docs/                 # setup, deployment and feature notes
├── Dockerfile
└── nginx.conf
```

## Author

Built by [William Dumbili](https://www.linkedin.com/in/william-dumbili-6073032b0), Computer Science (First Class), Kingston University.
