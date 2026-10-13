# Configuring Logging in Django

> [!NOTE]
> **Prerequisites:**
>
> 1. This guide assumes you have already configured environment variables using `django-environ` and set up API endpoints. If you haven't, complete the **[Configuring Environment Variables in Django](/docs/1_ENVIRONMENT_VARIABLES_SETUP.md)** and **[Calling External APIs](/docs/2_CALLING_EXTERNAL_APIS.md)** exercises before continuing.
> 2. **Database & Migrations Setup:** Django requires a configured database and applied migrations (such as user models and the `django_session` table) to run the application server properly. In this project, database configurations are loaded dynamically via environment variables using PostgreSQL.
>
> To use PostgreSQL with Python, install `psycopg`:
>
> ```bash
> uv add psycopg
> ```
>
> _(If `psycopg` has compatibility issues with your system, try `psycopg2` or `psycopg2-binary`)_.
>
> Ensure database connection settings are configured in your local `.env` file:
>
> ```env
> DB_ENGINE="django.db.backends.postgresql"
> DB_HOST="127.0.0.1"
> DB_PORT=5432
> DB_NAME="django_exercises"
> DB_USER="postgres"
> DB_PASSWORD="your_postgres_password"
> ```
>
> Verify the `DATABASES` setting inside `project/settings/base.py`:
>
> ```python
> DATABASES = {
>     "default": {
>         "ENGINE": env.str("DB_ENGINE"),
>         "HOST": env.str("DB_HOST"),
>         "PORT": env.int("DB_PORT"),
>         "NAME": env.str("DB_NAME"),
>         "USER": env.str("DB_USER"),
>         "PASSWORD": env.str("DB_PASSWORD"),
>     }
> }
> ```
>
> And ensure all migrations are applied:
>
> ```bash
> python manage.py migrate
> ```

---

## What is Logging and Why is it Important?

Logging is the mechanism of recording events, diagnostic messages, errors, and system information during application runtime.

While many developers start debugging using `print()` statements, relying on `print()` in production causes multiple drawbacks:
- `print()` writes plain text directly to standard output without timestamps, source context, or severity levels.
- You cannot easily disable or filter `print()` statements based on environment (e.g., debug vs. production).
- You cannot easily redirect messages to files, rotating logs, or monitoring services without rewriting code.

### Python Logging Levels

Python provides five standard logging levels to categorize messages by severity:

| Level | Numerical Value | Description |
|---|---|---|
| **`DEBUG`** | 10 | Low-level diagnostic details for development and troubleshooting. |
| **`INFO`** | 20 | General runtime events confirming normal application flow. |
| **`WARNING`** | 30 | Warnings about unexpected behavior or potential future problems that don't halt operation. |
| **`ERROR`** | 40 | Runtime errors preventing specific actions from completing. |
| **`CRITICAL`** | 50 | Severe failures that may prevent the entire application from continuing. |

---

## Core Components of Django Logging

Django uses Python's built-in `logging` module configured via Python's `dictConfig` format. The system is composed of four main elements:

1. **Loggers:** The entry point where application code posts messages (`logging.getLogger(__name__)`).
2. **Handlers:** Destinations where log records are sent (e.g., console output, file storage, email notifications).
3. **Formatters:** Define the visual layout, timestamp format, and metadata displayed with each log record.
4. **Filters:** Provide fine-grained control to filter which log messages pass from a logger to a handler.

---

## Step-1: Configure Logging in Settings

Open `project/settings/base.py` and add the `LOGGING` dictionary:

```python
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "verbose": {"format": "%(levelname)s %(asctime)s %(module)s %(message)s"}
    },
    "handlers": {
        "console": {
            "class": "logging.StreamHandler",
            "level": "DEBUG",
        },
    },
    "root": {
        "handlers": ["console"],
        "level": "DEBUG",
        "propagate": True,
    },
}
```

### Breakdown of the Configuration:

- **`"version": 1`**: Specifies the schema version for `dictConfig` (currently 1 is the only supported version).
- **`"disable_existing_loggers": False`**: Ensures that existing loggers (such as Django's built-in framework loggers) remain active and are not suppressed.
- **`"formatters"`**:
  - Defines the `"verbose"` format string:
    - `%(levelname)s`: The severity level (DEBUG, INFO, WARNING, etc.).
    - `%(asctime)s`: Human-readable date and timestamp when the log event occurred.
    - `%(module)s`: Name of the Python module/file that triggered the log.
    - `%(message)s`: The actual log message passed to the logger.
- **`"handlers"`**:
  - `"console"`: Uses `logging.StreamHandler` to print formatted log messages to the terminal console (`sys.stderr`).
  - `"level": "DEBUG"`: Ensures the handler processes all messages from DEBUG level and above.
- **`"root"`**:
  - Configures the root logger across the application to direct all messages to the `"console"` handler with level `"DEBUG"` and propagation enabled.

---

## Step-2: Use the Logger in Views

Open `firstapp/views.py` and create an endpoint that logs messages at various severity levels:

```python
import logging
from django.http import JsonResponse
from rest_framework.decorators import api_view


@api_view(["GET"])
def logging_message(request) -> JsonResponse:
    try:
        logger = logging.getLogger(__name__)
        logger.debug("This is a test debug message.")
        logger.info("This is a test info message.")
        logger.warning("This is a test warning message.")
        logger.error("This is a test error message.")
        logger.critical("This is a test critical message.")

        return JsonResponse({"message": "Log message sent successfully."})
    except Exception as e:
        return JsonResponse({"error": str(e)}, status=500)
```

### What is happening here?

1. **`logging.getLogger(__name__)`**: Creates or retrieves a logger instance scoped to the current module (`firstapp.views`). Using `__name__` makes it easy to trace which file generated the log.
2. **`logger.<level>(...)`**: Emits log entries at each severity level (`debug`, `info`, `warning`, `error`, and `critical`).
3. **Response**: Returns a JSON response confirming that the messages were processed.

---

## Step-3: Register the URL Route

Open `project/urls.py` and register the `logging-message/` endpoint:

```python
from django.contrib import admin
from django.urls import path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from firstapp import views

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/docs", SpectacularSwaggerView.as_view(url_name="schema"), name="docs"),
    path("api/schema", SpectacularAPIView.as_view(), name="schema"),
    path("generate-qrcode/", views.generate_qrcode, name="generate_qrcode"),
    path("generate-barcode/", views.generate_barcode, name="generate_barcode"),
    path("get-data/", views.get_data, name="get_data"),
    path("post-data/", views.post_data, name="post_data"),
    path("send-email/", views.send_email_to_user, name="send_email_to_user"),
    # Logging test endpoint
    path("logging-message/", views.logging_message, name="logging_message"),
]
```

---

## Step-4: Testing the Logging Endpoint

### 1. Start the Development Server

```bash
uv run manage.py runserver
```

### 2. Trigger the Endpoint

Open your browser or run a curl command to visit the endpoint:

```text
http://127.0.0.1:8000/logging-message/
```

### 3. API Response

```json
{
  "message": "Log message sent successfully."
}
```

### 4. Console Output

In the terminal where your server is running, you will see the formatted log messages printed with timestamps, severity levels, and the module name:

```text
DEBUG 2026-10-14 00:20:15,123 views This is a test debug message.
INFO 2026-10-14 00:20:15,124 views This is a test info message.
WARNING 2026-10-14 00:20:15,124 views This is a test warning message.
ERROR 2026-10-14 00:20:15,125 views This is a test error message.
CRITICAL 2026-10-14 00:20:15,125 views This is a test critical message.
```

---

## Best Practices for Logging in Production

1. **Never Log Sensitive Information:** Avoid logging secrets, passwords, tokens, API keys, or personally identifiable information (PII).
2. **Environment-Specific Levels:** In development, use `DEBUG` to see detailed execution paths. In production, change the root level to `INFO` or `WARNING` to prevent log storage overflow and maintain server performance.
3. **Use Structured Logging:** In larger cloud deployments, consider formatting logs in JSON format for automated ingestion by log aggregators (e.g., Datadog, AWS CloudWatch, Grafana Loki).
4. **Log Exceptions with `logger.exception()`:** In `try...except` blocks, calling `logger.exception("Descriptive message")` automatically captures and includes the full traceback.

---

## Project Structure

After configuring logging, your project structure looks like this:

```text
root_directory/
|--coreapp/
|  |--management/
|  |  |--commands/
|  |  |  |--create_demo_users.py
|  |--migrations/
|  |--admin.py
|  |--apps.py
|  |--models.py
|--firstapp/
|  |--migrations/
|  |--admin.py
|  |--apps.py
|  |--models.py
|  |--views.py
|--project/
|  |--settings/
|  |  |--base.py
|  |  |--local.py
|  |--urls.py
|--manage.py
|--pyproject.toml
|--README.md
|--schema.yml
|--uv.lock
```

---

## Final Thoughts

You have now successfully learned how to:

- Understand the difference between `print()` and standard Python/Django logging
- Recognize the five logging severity levels (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`)
- Configure loggers, formatters, and handlers inside `settings/base.py`
- Retrieve module-scoped loggers using `logging.getLogger(__name__)`
- Inspect structured log output in the server console
