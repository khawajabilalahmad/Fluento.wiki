Security Measures: Fluento AI

This document describes the security practices and safeguards implemented in the Fluento AI MVP to protect credentials, user data, and system resources.

1. Secrets & Credentials Management

Environment Variables: API keys and sensitive credentials, including GOOGLE_API_KEY and the Groq API_KEY, are not hardcoded in the source code. They are loaded dynamically using os.getenv().

Git Ignore: The .env file, venv/ directory, and local SQLite database (fluento.db) are excluded from version control through .gitignore. This helps prevent accidental exposure of credentials and local data in the repository.

2. API & Network Security — CORS

Origin Allowlist: The FastAPI backend uses CORS middleware and allows requests only from the configured local frontend origins:

* http://localhost:5173

* http://localhost:3000

This prevents unauthorized browser-based cross-origin requests from arbitrary domains.

3. Database Security — SQL Injection Prevention

SQLAlchemy ORM: Database operations use SQLAlchemy ORM rather than manually constructed SQL queries.
User-provided data, such as transcript content, is therefore handled through ORM operations instead of being directly concatenated into SQL statements, reducing the risk of SQL injection.

4. File System & Resource Management

Audio files uploaded to /api/conversation/turn are temporarily stored on disk during processing.

Guaranteed Cleanup: File handling is wrapped in a try...finally block.
os.remove() is used to remove temporary WebM input files and generated MP3 files after processing.
The cleanup executes even when an error occurs during request processing.

This prevents temporary audio files from accumulating and unnecessarily consuming disk space.

5. Input Validation & LLM Output Security

Request Validation

FastAPI validates the required audio upload parameter. Requests without the required audio file are rejected before the audio-processing pipeline is executed.

Structured LLM Outputs

The agent does not rely on unrestricted raw model output for mistake analysis or lesson generation.

LangChain's with_structured_output() is used with Pydantic schemas such as:

* MistakeAnalysis

* Lesson

This provides structured and validated data for downstream application logic.

Error Handling

Database connection errors and malformed history payloads are handled using explicit try...except blocks.

Instead of exposing internal exceptions or stack traces to users, the application uses fallback behavior where appropriate.

MVP Security Note: These measures provide basic application-level protection for the MVP. They should not be considered a complete production security model. Production deployment would require additional controls such as authentication, authorization, rate limiting, HTTPS, stronger file validation, monitoring, and infrastructure-level security.