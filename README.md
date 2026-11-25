# Legal Disclaimer Generator: Backend

Rails API backend for a legal disclaimer generator. It uses the OpenAI GPT-4 API to generate legal disclaimers on request and stores them in PostgreSQL.

## Tech stack
- Ruby on Rails (API mode)
- PostgreSQL
- OpenAI API (GPT-4)
- Deployed on Railway

## Setup
1. Install the Ruby version listed in `.ruby-version`.
2. Run `bundle install`.
3. Create and migrate the database with `rails db:create db:migrate`.
4. Set these environment variables: `DATABASE_URL`, `SECRET_KEY_BASE`, `OPENAI_API_KEY`.
5. Start the server with `rails server`.

## Notes
- CORS is configured for the frontend widget that calls this API.
- Built as part of a remote apprenticeship project.
