# AI News Curator

An AI-powered news aggregation and personalization pipeline that automatically collects AI-related content, generates concise digests, ranks articles based on a user profile, and delivers a personalized daily AI news email.

The system combines automated scraping, LLM-powered summarization and ranking, PostgreSQL persistence, scheduled GitHub Actions workflows, and email delivery into an end-to-end pipeline.

## Overview

Keeping up with AI news, research, product launches, and technical content can be overwhelming. This project automates the process.

The pipeline collects content from multiple AI-related sources, stores it in PostgreSQL, generates structured summaries using an LLM, ranks the content according to a user's interests and expertise, and sends the most relevant articles as a daily email digest.

```text
                    GitHub Actions
                         |
                         | Scheduled Daily Run
                         v
                  Content Collection
                         |
          +--------------+--------------+
          v              v              v
       YouTube         OpenAI        Anthropic
          |              |              |
          +--------------+--------------+
                         v
                  PostgreSQL Database
                     (Supabase)
                         |
                         v
                   Digest Agent
                  LLM Summarization
                         |
                         v
                   Curator Agent
                Personalized Ranking
                         |
                         v
                    Email Agent
                         |
                         v
                  Personalized Digest
```

## Features

- Automated collection of AI-related content
- YouTube channel monitoring and video metadata extraction
- OpenAI and Anthropic content collection
- PostgreSQL-based data persistence
- LLM-generated structured article digests
- Personalized content ranking based on a user profile
- Relevance scoring from `0.0` to `10.0`
- AI-generated daily email introductions
- HTML and Markdown email generation
- Automated Gmail delivery
- Daily scheduled execution using GitHub Actions
- Cloud PostgreSQL using Supabase
- Manual workflow execution for testing

## Project Structure

```text
ai-news/
|
├── app/
│   ├── agent/
│   │   ├── digest_agent.py
│   │   ├── curator_agent.py
│   │   └── email_agent.py
│   │
│   ├── database/
│   │   ├── database.py
│   │   ├── models.py
│   │   └── repository.py
│   │
│   ├── profiles/
│   │   └── user_profile.py
│   │
│   ├── scrapers/
│   │   ├── youtube.py
│   │   ├── openai.py
│   │   └── anthropic.py
│   │
│   ├── services/
│   │   ├── process_digest.py
│   │   ├── process_email.py
│   │   └── email.py
│   │
│   ├── config.py
│   └── runner.py
│
├── .github/
│   └── workflows/
│       └── daily-digest.yml
│
├── main.py
├── pyproject.toml
├── uv.lock
├── .env.example
└── README.md
```

## How It Works

### 1. Content Collection

The system collects recent AI-related content from configured sources:

- YouTube channels
- OpenAI
- Anthropic

Each source is processed into a consistent format before being stored.

### 2. Database Storage

Collected articles and videos are stored in PostgreSQL.

The project supports both local and cloud database environments:

```text
Local Development                 GitHub Actions
      |                                 |
      v                                 v
Docker PostgreSQL              Supabase PostgreSQL
```

The application uses `DATABASE_URL` when available and falls back to local PostgreSQL environment variables for development.

### 3. AI Digest Generation

Each article or video is processed by the `DigestAgent`, which generates structured output:

```json
{
  "title": "Concise AI-generated title",
  "summary": "A short summary explaining the key points and significance."
}
```

The digest focuses on the main ideas, technical significance, practical implications, and actionable insights.

### 4. Personalized Content Ranking

The `CuratorAgent` ranks generated digests according to a configurable user profile.

Ranking considers:

1. Relevance to user interests and background
2. Technical depth and practical value
3. Novelty and significance
4. Alignment with expertise level
5. Actionability and real-world applicability

Each article receives a rank, relevance score, and short explanation.

### 5. Email Generation

The `EmailAgent` creates a personalized introduction based on the highest-ranked articles.

The final digest contains:

- Personalized greeting
- Current date
- AI-generated introduction
- Top ranked articles
- Article summaries
- Links to original sources

The digest is generated in both Markdown and HTML formats.

### 6. Email Delivery

The final digest is delivered using Gmail SMTP.

```text
Ranked Articles
      |
      v
Generate Introduction
      |
      v
Create Markdown Digest
      |
      v
Generate HTML Email
      |
      v
Send via Gmail SMTP
```

## LLM Integration

The project uses the Groq API through the OpenAI-compatible Python client.

Current model:

```text
openai/gpt-oss-20b
```

The LLM is used for:

- Article summarization
- Digest generation
- Personalized ranking
- Ranking explanations
- Email introduction generation

Structured outputs are validated using Pydantic models.

## User Personalization

Content ranking is driven by a configurable user profile containing information such as:

- Background
- Expertise level
- AI interests
- Content preferences

This allows the same set of articles to be ranked differently for different users.

## Automation with GitHub Actions

The complete pipeline is automated using GitHub Actions.

The workflow can be triggered:

- Automatically on a daily schedule
- Manually using `workflow_dispatch`

Workflow responsibilities:

```text
Checkout Repository
        |
        v
Setup Python
        |
        v
Install uv
        |
        v
Install Dependencies
        |
        v
Load GitHub Secrets
        |
        v
Run AI News Curator
```

Required GitHub Secrets:

```text
DATABASE_URL
GROQ_API_KEY
MY_EMAIL
APP_PASSWORD
```

Sensitive values are stored as GitHub Secrets and are not committed to the repository.

## Database Configuration

### Local Development

For local development, PostgreSQL can run through Docker using:

```text
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_HOST
POSTGRES_PORT
POSTGRES_DB
```

### Cloud Execution

For GitHub Actions, the application uses a Supabase PostgreSQL connection through:

```text
DATABASE_URL
```

This allows the scheduled workflow to access a persistent database without depending on a local machine.

## Environment Variables

Create a `.env` file based on `.env.example`:

```env
# LLM
GROQ_API_KEY=

# Cloud Database
DATABASE_URL=

# Local PostgreSQL fallback
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=ai_news_aggregator

# Email
MY_EMAIL=
APP_PASSWORD=
```

Never commit your `.env` file or API keys.

## Running the Pipeline

Run the complete pipeline from the project root:

```bash
uv run python main.py
```

The pipeline performs:

```text
Scrape Content
      |
      v
Store Content
      |
      v
Generate Digests
      |
      v
Store Digests
      |
      v
Rank Articles
      |
      v
Generate Email
      |
      v
Send Daily Digest
```

Individual services can also be run as modules:

```bash
uv run python -m app.services.process_email
```

## Tech Stack

### Backend
- Python
- SQLAlchemy
- Pydantic
- PostgreSQL

### AI
- Groq API
- OpenAI-compatible Python client
- `openai/gpt-oss-20b`

### Data Sources
- YouTube
- OpenAI
- Anthropic

### Infrastructure
- Docker
- Supabase PostgreSQL
- GitHub Actions
- uv

### Email
- Gmail SMTP
- Markdown
- HTML email templates

## Design Decisions

### Why PostgreSQL?

The project needs persistent storage for scraped content, generated digests, rankings, and historical data. PostgreSQL provides structured and extensible storage for the pipeline.

### Why GitHub Actions?

The pipeline needs scheduled execution but does not require a continuously running server. GitHub Actions provides scheduled workflows, manual triggering, secret management, and cloud execution.

### Why Separate AI Agents?

The pipeline separates responsibilities:

```text
DigestAgent
    -> Summarization

CuratorAgent
    -> Personalized Ranking

EmailAgent
    -> Email Introduction Generation
```

This keeps the system modular and makes individual stages easier to modify or replace.

## Future Improvements

- Web frontend for browsing daily digests
- FastAPI backend for exposing digest data
- Historical digest archive
- Search and filtering
- Multiple user profiles
- User authentication
- Custom interest selection
- Source management dashboard
- Semantic search with embeddings
- Vector database integration
- LLM evaluation and ranking quality analysis
- Analytics dashboard
- Real-time notifications

## Future Architecture

```text
                 GitHub Actions
                       |
                       v
                 AI News Pipeline
                       |
                       v
                Supabase PostgreSQL
                       |
                       v
                   FastAPI API
                       |
                       v
              Next.js / React Frontend
                       |
                       v
                 Daily AI Dashboard
```

The future frontend can allow users to browse today's AI news, AI-generated summaries, personalized rankings, relevance scores, ranking explanations, historical digests, and original content sources.

## Project Goal

This project demonstrates an end-to-end AI application rather than a simple LLM API call.

It combines:

```text
Data Collection
        +
Database Persistence
        +
LLM Summarization
        +
Personalized Ranking
        +
Structured Outputs
        +
Automated Scheduling
        +
Cloud Database
        +
Email Delivery
```

The goal is to build a scalable foundation for a personalized AI intelligence platform.

## License

This project is intended for educational and portfolio purposes.
