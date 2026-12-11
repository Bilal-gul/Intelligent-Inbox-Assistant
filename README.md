# Intelligent Inbox Assistant

Intelligent Inbox Assistant is a Python-based application that retrieves emails from Gmail, analyzes their content using an AI service, stores structured results in a database, and displays them through a Django web interface.

The project brings email summaries, extracted tasks, and events into a single workspace.

## Features

- Gmail integration through OAuth 2.0.
- Periodic checks for emails in the inbox and spam folders.
- Local tracking of retrieved messages to avoid downloading the same content repeatedly.
- HTML email processing and text extraction.
- AI-powered email classification, summarization, and information extraction.
- Structured storage of emails, tasks, events, and supporting evidence.
- A dark-themed web interface with search, category filters, and sorting.
- Email detail views with summaries, tasks, events, and source quotations.
- Docker-based service packaging and Docker Compose integration.

Available classification categories depend on the analysis service configuration.

## Architecture

The application consists of three main modules:

| Module | Responsibilities |
| --- | --- |
| Gmail Service and Web Interface | Retrieves emails, submits them for analysis, and displays stored results through Django. |
| Analysis API | Processes email content, generates summaries, classifies messages, extracts tasks and events, and submits results for persistence. |
| Database API | Validates and stores structured results in Microsoft SQL Server and provides endpoints for retrieving records. |

### Data Flow

1. The Gmail service retrieves email metadata and message bodies.
2. Each email is submitted to the analysis API.
3. The analysis service processes the content and produces a structured result.
4. The analysis service submits the result to the database API.
5. The database API stores the result in Microsoft SQL Server.
6. The Django interface retrieves stored records from the database API.

## Technology Stack

- **Language:** Python
- **Email Integration:** Gmail API, OAuth 2.0
- **API Framework:** FastAPI
- **Data Validation:** Pydantic
- **Content Processing:** BeautifulSoup
- **AI Processing:** External LLM API
- **Database:** Microsoft SQL Server
- **Web Framework:** Django
- **Frontend:** HTML, CSS, JavaScript
- **Containerization:** Docker and Docker Compose
- **Version Control:** Git and GitHub

## Project Structure

```text
Intelligent-Inbox-Assistant/
├── analysis_api/       # Email analysis service
├── database_api/       # Database access and persistence service
├── gmail_service/      # Gmail integration and Django web interface
└── README.md
```

Each module contains its own implementation files and dependency configuration. Docker Compose provides the shared service configuration.

## API Endpoints

### Analysis Service

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/emails/analyze` | Analyzes an email and returns a structured result. |

### Database Service

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/v1/analyses` | Persists an email analysis result. |
| GET | `/api/v1/emails` | Returns stored email records. |
| GET | `/api/v1/emails/{id}` | Returns the details of a stored email. |
| GET | `/api/v1/database/status` | Checks database connectivity. |

When enabled, FastAPI's interactive API documentation is available at `/docs` on the corresponding service.

## Email Input Format

The Gmail service submits one email per request.

```json
{
  "source_email_id": "gmail-message-id",
  "thread_id": "gmail-thread-id",
  "sender": "sender@example.com",
  "recipients": ["recipient@example.com"],
  "subject": "Project meeting",
  "received_at": "2026-12-11T10:00:00+00:00",
  "body_html": "<p>The project meeting is scheduled for tomorrow.</p>"
}
```

## Analysis Results

The analysis output includes:

- Source email identifier.
- Schema version.
- Classification information and tags.
- Email summary.
- Extracted tasks.
- Extracted events.
- Supporting quotations from the email.
- Processing status.

The API schemas define the exact field names, accepted values, and required fields. Information that cannot be determined from the email should remain unspecified rather than being invented.

## Requirements

For container-based execution:

- Docker Desktop or Docker Engine with Docker Compose.
- A Google Cloud project with the Gmail API enabled.
- An OAuth desktop client configuration.
- A Gmail account authorized to use the application.
- Credentials for the configured AI provider.
- A Microsoft SQL Server instance, provided through the project configuration or separately.

For local execution, Python and the dependencies of each service are also required.

## Configuration

Configure each service before starting the application. Service-specific settings may include:

| Setting | Purpose |
| --- | --- |
| `ANALIZ_API_URL` | Analysis endpoint used by the Gmail service. |
| `EMAILS_API_URL` | Email listing endpoint used by the Django interface. |
| `GMAIL_DATA_DIR` | Directory for Gmail authorization tokens and local processing records. |
| `GMAIL_CREDENTIALS_FILE` | Path to the Google OAuth client configuration. |
| `DJANGO_SECRET_KEY` | Secret key used by Django. |

The analysis provider and database connection settings are configured in their respective services.

Inside a Docker Compose network, services communicate using their configured service names and internal ports. Browser access uses the host ports published by Compose.

## Gmail Authorization

1. Enable the Gmail API in a Google Cloud project.
2. Configure the OAuth consent screen.
3. Create an OAuth client with the **Desktop app** application type.
4. Download the client configuration as `credentials.json`.
5. If the application is in testing mode, add the Gmail account as a test user.
6. Run the authorization flow on the host computer and approve email access.
7. Make the generated token available to the Gmail service.

`credentials.json` identifies the OAuth application. `token.json` stores the account's authorization tokens.

For Docker execution, authorization files should be mounted from the host rather than included in the image. The data directory must remain writable so refreshed tokens and processing records can be saved.

If Google returns an expired or revoked token error, stop the Gmail service and repeat authorization using the configured token location.

## Running with Docker Compose

From the directory containing the project's Compose file, run:

```bash
docker compose up --build
```

To run services in the background:

```bash
docker compose up --build -d
```

To view service logs:

```bash
docker compose logs -f
```

To stop the application:

```bash
docker compose down
```

Open the web interface using the host port configured for the Django service.

Database storage and Gmail processing data should use persistent volumes or bind mounts. Avoid removing these volumes unless you intend to reset the stored data.

## Running Services Locally

Each service can also be started separately for development.

1. Create and activate a Python virtual environment.
2. Install the dependencies required by each module.
3. Start Microsoft SQL Server and the database API.
4. Start the analysis API.
5. Start the Django web interface.
6. Start the Gmail polling service.

From the `gmail_service` directory:

```bash
python -m pip install -r requirements.txt
```

Start the web interface:

```bash
python manage.py runserver 8001
```

In a separate terminal, start Gmail polling:

```bash
python gmail_oku.py
```

Use the startup commands provided by the analysis and database modules for those services. Services running on the same host must use different listening ports.

## Security and Data Handling

Do not commit:

- OAuth client credentials.
- Access or refresh tokens.
- AI provider API keys.
- Database passwords.
- Private environment files.
- Retrieved email content or analysis records.

Use `.gitignore` to exclude local secrets and data from Git, and `.dockerignore` to exclude them from image builds.

Email content must be treated as untrusted input. Instructions embedded in an email must not override the analysis service's rules. AI-generated output should be validated before storage and display.

When an external AI provider is configured, email content may be transmitted to that provider. Use dedicated test emails during development and demonstration.

## Current Limitations

- The application is currently developed around a dedicated project Gmail account.
- Classification categories depend on the configured analysis service.
- AI extraction may produce incorrect or incomplete results and requires review.
- Gmail authorization may need to be renewed.
- The local polling service requires its host environment to remain running.
- Multi-user account isolation and public distribution require additional development.

## Planned Improvements

- Additional classification categories.
- Task completion and editing.
- Upcoming deadline and overdue task views.
- Calendar integration.
- Automatic interface updates.
- Improved error recovery and processing status tracking.
- Desktop notifications and system tray support.
- User-specific Gmail account management.

## Project Purpose

This application is developed as an educational software project to explore API integration, natural language processing, database design, web development, and container-based deployment.
