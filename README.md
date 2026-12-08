# RecoverIQ – AI-Powered Revenue Recovery Platform

RecoverIQ is an AI-assisted revenue recovery platform built with FastAPI that helps businesses identify and manage revenue lost through failed payments, abandoned checkouts, and failed subscription charges.

It processes payment failure events, diagnoses potential root causes using Groq LLM or deterministic fallback logic, and selects appropriate recovery actions through a policy-driven decision engine. Every decision and execution step is recorded through an audit trail for transparency and traceability.

RecoverIQ includes a synthetic data environment for demonstrating the complete recovery workflow without requiring a live Razorpay integration. Groq and Razorpay credentials are optional.

## Key Features

- **Payment Failure Detection:** Generates synthetic payment failure and checkout abandonment scenarios.
- **Webhook Integration:** Accepts Razorpay test-mode webhook events for `payment.failed` and `subscription.charged.failed`.
- **AI-Powered Diagnosis:** Uses Groq LLM to analyze payment failures and identify potential root causes.
- **Fallback Diagnosis:** Uses deterministic failure-code analysis when the Groq API is unavailable.
- **Policy-Based Decision Engine:** Selects recovery actions based on predefined business rules, retry limits, cooldown periods, and escalation conditions.
- **Recovery Execution:** Executes or simulates recovery actions based on the selected policy.
- **Audit Trail:** Maintains a record of diagnoses, decisions, actions, and execution outcomes.
- **Recovery Analytics:** Tracks at-risk revenue, simulated recovered revenue, recovery rates, pending cases, and escalations.
- **Dashboard:** Provides a lightweight interface to monitor recovery cases and pipeline activity.

## Tech Stack

| Category | Technologies |
| --- | --- |
| Language | Python |
| Backend Framework | FastAPI |
| ORM | SQLAlchemy |
| Database | SQLite |
| Templating | Jinja2 |
| LLM Integration | Groq API |
| Payment Integration | Razorpay SDK |
| API Documentation | Swagger UI / OpenAPI |

## System Architecture

RecoverIQ follows a structured revenue recovery pipeline:

1. **Event Detection:** Receives payment failure events through Razorpay webhooks or synthetic data.
2. **Root Cause Analysis:** Uses Groq LLM or deterministic fallback logic to identify potential failure reasons.
3. **Policy Evaluation:** Evaluates recovery rules, retry limits, cooldown periods, and escalation conditions.
4. **Action Execution:** Executes or simulates the selected recovery action.
5. **Audit & Monitoring:** Stores execution history and updates recovery metrics.

## Project Structure

```text
app/
  main.py            FastAPI app, routes, Razorpay webhook, dashboard HTML
  database.py        SQLite and SQLAlchemy setup
  models.py          Case and AuditLog database models
  seed_data.py       Synthetic event generator
  diagnosis.py       Groq diagnosis and deterministic fallback
  policy.py          Recovery policy engine and retry controls
  executor.py        Action execution and audit logging
  metrics.py         Recovery metrics and analytics
  razorpay_client.py Razorpay test-mode payment-link helper

.env.example         Example environment configuration
requirements.txt     Python dependencies
revenue_recovery.db  Local SQLite database (generated at runtime)
```

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd recoveriq
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

Activate it on macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the following variables if you want to enable external integrations:

```env
GROQ_API_KEY=your_groq_api_key

RAZORPAY_KEY_ID=your_razorpay_test_key
RAZORPAY_KEY_SECRET=your_razorpay_test_secret
RAZORPAY_WEBHOOK_SECRET=your_razorpay_webhook_secret

DATABASE_URL=sqlite:///./revenue_recovery.db
```

### Environment Configuration

- `GROQ_API_KEY`: Enables LLM-based payment failure diagnosis.
- `RAZORPAY_KEY_ID`: Razorpay test-mode API key.
- `RAZORPAY_KEY_SECRET`: Razorpay test-mode API secret.
- `RAZORPAY_WEBHOOK_SECRET`: Used to verify incoming webhook signatures.
- `DATABASE_URL`: Database connection string. Defaults to SQLite.

### 5. Start the application

```bash
uvicorn app.main:app --reload
```

Access the application:

| Resource | URL |
| --- | --- |
| Dashboard | http://localhost:8000/dashboard |
| API Documentation | http://localhost:8000/docs |

## Demo Workflow

You can explore the complete recovery pipeline without connecting external services.

1. Start the FastAPI application.
2. Navigate to the dashboard.
3. Click **Seed 100 Synthetic Cases** to generate sample payment failure scenarios.
4. Click **Run Pipeline Pass** to process pending cases.
5. Run additional pipeline passes to observe retry and cooldown behavior.
6. Monitor at-risk revenue, simulated recovered revenue, recovery rate, pending cases, and escalations.
7. Open individual cases to inspect their diagnosis, recovery decisions, and audit history.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/seed?count=100` | Generate synthetic recovery cases |
| `POST` | `/process?limit=20` | Process pending recovery cases |
| `GET` | `/cases?limit=100` | Retrieve recent recovery cases |
| `GET` | `/cases?status=detected` | Filter cases by status |
| `GET` | `/cases/{case_id}` | Retrieve individual case details |
| `GET` | `/cases/{case_id}/audit` | Retrieve case audit history |
| `GET` | `/metrics` | Retrieve recovery analytics |
| `POST` | `/webhook/razorpay` | Receive Razorpay payment failure events |
| `GET` | `/dashboard` | Access the monitoring dashboard |

## Recovery Pipeline

Each processing cycle follows these steps:

1. Retrieve pending recovery cases.
2. Diagnose the likely failure reason using Groq or deterministic fallback logic.
3. Store the diagnosis, confidence, and reasoning.
4. Evaluate the corresponding recovery policy.
5. Validate retry limits and cooldown conditions.
6. Execute or simulate the selected recovery action.
7. Update the case status based on the execution outcome.
8. Record the complete decision and execution history in the audit log.

The default processing limit is 20 cases per pipeline pass. A short delay between LLM requests helps reduce the likelihood of exceeding free-tier API rate limits.

## Razorpay Test Mode Integration

RecoverIQ supports optional Razorpay test-mode integration.

To receive webhook events:

1. Create a Razorpay account.
2. Switch to Test Mode.
3. Generate test API credentials.
4. Add the credentials to your `.env` file.
5. Expose your local application using ngrok:

```bash
ngrok http 8000
```

6. Configure the webhook URL in Razorpay:

```text
https://your-ngrok-url/webhook/razorpay
```

7. Enable the required payment failure events.
8. Configure the webhook secret in your environment variables.

**Note:** Use test-mode credentials only for development and testing. Never commit API keys or secrets to version control.

## Current Limitations

- Recovery success is simulated locally. Actual payment recovery requires integration with real payment status events and a verified payment workflow.
- Reminder and notification actions are recorded but are not currently delivered through email, SMS, or WhatsApp.
- The root-cause classification system uses a limited set of predefined failure categories.
- The dashboard is embedded within the FastAPI application rather than implemented as a separate frontend.
- SQLite is used for local development and demonstration purposes.

## Future Improvements

- Integrate PostgreSQL for more robust data persistence.
- Implement background job processing for asynchronous recovery workflows.
- Add email and SMS notifications for payment reminders.
- Introduce more granular failure classification and recovery policies.
- Improve recovery analytics with historical trends and reporting.
- Integrate real payment status verification to replace simulated recovery outcomes.

## Project Objective

RecoverIQ explores how AI-assisted diagnosis and rule-based automation can work together to reduce payment-related revenue leakage.

By combining event-driven processing, LLM integration, policy-based decision-making, and auditability, the project demonstrates a practical approach to building intelligent and controlled backend automation systems.
