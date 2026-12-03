# Legal Disclaimer Generator: Backend

Rails API backend for an AI legal disclaimer generator. It uses the OpenAI GPT-4 API to generate legal disclaimers on request and stores each user's disclaimers in PostgreSQL.

**Live app:** https://widget-production-a68c.up.railway.app
**Frontend repo:** https://github.com/xdarksamusx/widget (React)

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
- Prompt tuned after feedback from 10 testers: output raised to about 150 words, with prompt changes for tone, verbosity, and specificity.
