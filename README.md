# MusiStash Engineering Case Study

MusiStash is an AI-assisted music technology platform built to help independent artists understand audience and market signals and present music projects to potential supporters.

This repository is a sanitized case study. It intentionally contains no production source code, credentials, customer data, private URLs, model artifacts, or proprietary scoring logic.

## Role and scope

I founded MusiStash and led product and engineering work across the web application, data integrations, artist workflows, and audio/market analysis experiments. According to the project's July 2026 résumé record, the platform had served 3,500+ users, onboarded 30+ artists, and analyzed multi-platform data associated with 10,000+ artists.

Those figures describe historical product activity; they are not software performance benchmarks.

## Product problem

Independent artists operate across fragmented streaming, social, content, and business systems. The engineering challenge was to turn those signals into an understandable workflow while supporting artist profiles, project discovery, user accounts, and data-informed analysis in one product.

## Sanitized architecture

```mermaid
flowchart LR
    WEB[React / TypeScript web app] --> API[Python API services]
    WEB --> AUTH[Authentication and profiles]
    API --> DB[(Application database)]
    API --> MUSIC[Music-platform integrations]
    API --> ANALYSIS[Audio and market analysis]
    ANALYSIS --> INSIGHTS[Artist-facing insights]
    DB --> INSIGHTS
```

The diagram captures component responsibilities visible in the private development repository without disclosing deployment details, credentials, schemas, customer information, or proprietary algorithms.

## Engineering responsibilities

- Built React and TypeScript product surfaces for artist, project, authentication, and discovery workflows.
- Developed Python services for platform integrations and analysis experiments.
- Integrated database-backed profiles, application data, and role-aware user flows.
- Iterated on audio, genre, audience, and market-signal analysis concepts.
- Produced deployment, schema-migration, and operational troubleshooting workflows during product development.

## Key decisions and tradeoffs

### Separate product UX from analysis services

Keeping interactive product flows separate from Python analysis services allowed each layer to evolve independently, but introduced API-versioning, deployment, and observability requirements.

### Combine first-party workflow data with external signals

External music-platform data adds context but also brings rate limits, changing schemas, incomplete coverage, and platform-policy constraints. Product copy must distinguish observed data from modeled interpretation.

### Protect proprietary and user data

The original development repository accumulated environment files, generated builds, local dependencies, database migrations, and operational scripts. It was made private rather than presenting an unsafe snapshot as an open-source project. A future public code release would require clean-room extraction and a full history-level secret review.

## What is demonstrated here

- Product and systems decomposition.
- Full-stack ownership across frontend, backend, data, and deployment concerns.
- Judgment about what should—and should not—be published.
- Communication of architecture without exposing users, partners, credentials, or proprietary implementation.

## What is not claimed

- The private scoring or recommendation logic is not reproduced here.
- Historical user and artist counts do not establish model accuracy or commercial performance.
- No investment return, artist outcome, benchmark, or predictive-accuracy claim is made.
- This repository is not an installable open-source version of the production platform.

## Screenshots

Only sanitized, permission-cleared screenshots should be added:

1. `docs/images/artist-discovery.png` - discovery interface populated with synthetic profiles.
2. `docs/images/artist-dashboard.png` - dashboard with synthetic metrics and names.
3. `docs/images/analysis-workflow.png` - analysis input/output with proprietary scores redacted.

Each image should be reviewed for names, emails, identifiers, tokens, URLs, analytics IDs, and partner information before publication.

## Future public artifacts

- A synthetic-data API contract showing the boundary between product and analysis services.
- A small clean-room audio-feature extraction example using openly licensed audio.
- An architecture decision record covering provider abstraction and data provenance.
- A threat model for authentication, uploads, third-party integrations, and model output.

## Contact

See [Akshat Thapliyal's portfolio](https://akshathap06.github.io/) for current work and contact information.

## License

This case study is documentation only. No license has been selected; all rights remain with the repository owner.

