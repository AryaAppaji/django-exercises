# Generating PDFs in Django using Playwright

> [!NOTE]
> **Prerequisites:**
>
> 1. This guide assumes you have already configured environment variables using `django-environ`, created a custom user model, and populated demo users. If you haven't, complete the **[Configuring Environment Variables in Django](/docs/1_ENVIRONMENT_VARIABLES_SETUP.md)**, **[Creating a Custom User Model](/docs/5_CREATING_CUSTOM_USER_MODEL.md)**, and **[Custom Management Commands](/docs/6_CUSTOM_COMMANDS.md)** exercises before continuing.
> 2. **Database & Migrations Setup:** Django requires a configured database and applied migrations (such as user models and the `django_session` table) to query user records and run the application server. In this project, database configurations are loaded dynamically via environment variables using PostgreSQL.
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
> And ensure all migrations are applied and demo users are seeded:
>
> ```bash
> python manage.py migrate
> python manage.py create_demo_users
> ```

---

## What is HTML-to-PDF Generation and Why Use Playwright?

In real-world Django applications, generating PDFs is a common requirement for:
- Invoices and billing receipts
- User reports and analytics exports
- Certificates, tickets, and printable summaries

Traditional Python PDF libraries (such as ReportLab) require positioning every text block, table, and border manually using coordinates. In contrast, **HTML-to-PDF generation** lets you design documents with familiar HTML and CSS using Django's template engine, and then render them into a PDF.

### Why Use `playwright`?

**Playwright** is a browser automation library that controls headless Chromium, Firefox, and WebKit browsers. Using headless Chromium for PDF generation offers major advantages:
- **Modern CSS Support:** Full support for Flexbox, CSS Grid, custom fonts, tables, and background colors/images.
- **Pixel-Accurate Rendering:** What you see in a Chromium browser matches the exported PDF output.
- **Seamless Django Template Integration:** Reuse Django's built-in `render_to_string()` utility to populate dynamic database records into an HTML template before rendering it to PDF.

---

## Step-1: Install `playwright` and Browser Binaries

Add `playwright` to your project dependencies:

If you are using `uv`:

```bash
uv add playwright
```

Or if you are using `pip`:

```bash
pip install playwright
```

After installing the Python package, download the Chromium browser binary required by Playwright:

```bash
uv run playwright install chromium
```

Or if using standard `pip` / active virtual environment:

```bash
playwright install chromium
```

---

## Step-2: Create the HTML Template

Django automatically discovers templates stored inside a `templates/` directory within any installed app because `"APP_DIRS": True` is enabled in `TEMPLATES` inside `project/settings/base.py`.

Create the directory `firstapp/templates/` and add a file named `users_pdf.html`:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />

    <title>Document</title>

    <style>
      body {
        font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
        background-color: bisque;
      }
      table,
      tr,
      th,
      td {
        border: solid black 2px;
      }
    </style>
  </head>

  <body>
    <table>
      <tr>
        <th>S. No</th>
        <th>Username</th>
        <th>Phone Number</th>
        <th>Country</th>
      </tr>

      <!-- Looping Users -->
      {% for user in users %}
      <tr>
        <td>{{forloop.counter}}</td>
        <td>{{user.username}}</td>
        <td>{{user.phone_number}}</td>
        <td>{{user.country}}</td>
      </tr>
      {% endfor %}
    </table>
  </body>
</html>
```

### What is happening in the template?

- **`<style>` block:** Defines clean styling (`font-family`, `background-color: bisque`, and `table` borders) that Chromium will render into the PDF.
- **`{% for user in users %}`:** Iterates over the `CustomUser` queryset passed from the view.
- **`{{forloop.counter}}`:** Automatically displays a 1-based serial number (`1`, `2`, `3`, ...) for each row.

---

## Step-3: Implement the PDF Generation View

Open `firstapp/views.py`, import `HttpResponse`, `render_to_string`, and `sync_playwright`, and define the `users_page` view:

```python
from coreapp.models import CustomUser
from django.http import HttpResponse
from django.template.loader import render_to_string
from playwright.sync_api import sync_playwright


def users_page(request) -> HttpResponse:
    users = CustomUser.objects.filter(is_superuser=False)

    html_output = render_to_string("users_pdf.html", {"users": users}, request)

    with sync_playwright() as p:
        browser = p.chromium.launch()
        page = browser.new_page()
        page.set_content(html_output, wait_until="networkidle")
        pdf_bytes = page.pdf(format="A4", print_background=True)
        browser.close()

    response = HttpResponse(pdf_bytes, content_type="application/pdf")
    response["Content-Disposition"] = "inline; filename='users_list.pdf'"

    return response
```

---

## Step-4: What is Happening Here?

### 1. Querying Users and Rendering the HTML String

```python
users = CustomUser.objects.filter(is_superuser=False)
html_output = render_to_string("users_pdf.html", {"users": users}, request)
```

- Filters out superuser accounts so only regular/demo users are included in the report.
- `render_to_string()` compiles `firstapp/templates/users_pdf.html` with the `users` context and returns the rendered HTML as a Python string instead of an HTTP response.

### 2. Launching Headless Chromium via Playwright

```python
with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
```

Starts Playwright's synchronous context manager, launches a headless Chromium browser instance, and opens a blank page/tab.

### 3. Loading HTML and Generating PDF Bytes

```python
    page.set_content(html_output, wait_until="networkidle")
    pdf_bytes = page.pdf(format="A4", print_background=True)
    browser.close()
```

- `page.set_content(html_output, wait_until="networkidle")`: Injects the rendered HTML directly into the browser page and waits until any network resources finish loading.
- `page.pdf(format="A4", print_background=True)`: Prints the page into an in-memory `bytes` object formatted to `A4` paper size. Setting `print_background=True` ensures CSS background colors (like `background-color: bisque;`) are included in the generated PDF.
- `browser.close()`: Closes the headless browser process to free system memory.

### 4. Returning the PDF as an `HttpResponse`

```python
response = HttpResponse(pdf_bytes, content_type="application/pdf")
response["Content-Disposition"] = "inline; filename='users_list.pdf'"
```

- `content_type="application/pdf"` tells the browser the response body is a PDF document rather than HTML or JSON.
- `Content-Disposition` set to `inline` instructs the browser to display the PDF directly inside the browser tab with the suggested filename `users_list.pdf`. *(Change `inline` to `attachment` if you want the browser to immediately download the file instead).*

---

## Step-5: Register the URL Route

Open `project/urls.py` and register the `users-pdf/` endpoint:

```python
from django.contrib import admin
from django.urls import path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from firstapp import views

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/docs", SpectacularSwaggerView.as_view(url_name="schema"), name="docs"),
    path("api/schema", SpectacularAPIView.as_view(), name="schema"),
    path("cache-usage/", views.cache_usage, name="cache_usage"),
    path("generate-qrcode/", views.generate_qrcode, name="generate_qrcode"),
    path("generate-barcode/", views.generate_barcode, name="generate_barcode"),
    path("get-data/", views.get_data, name="get_data"),
    path("post-data/", views.post_data, name="post_data"),
    path("send-email/", views.send_email_to_user, name="send_email_to_user"),
    path("logging-message/", views.logging_message, name="logging_message"),
    # PDF generation endpoint
    path("users-pdf/", views.users_page, name="users_page"),
]
```

---

## Step-6: Running and Testing

### 1. Start the Development Server

```bash
uv run manage.py runserver
```

### 2. Open the PDF Endpoint in Your Browser

Visit:

```text
http://127.0.0.1:8000/users-pdf/
```

Your browser will render and display the generated `users_list.pdf` document inline, showing a styled table with columns **S. No**, **Username**, **Phone Number**, and **Country** populated from your database.

---

## Best Practices for PDF Generation in Production

1. **Always Close the Browser Safely:** Ensure `browser.close()` runs even if an error occurs during `page.pdf()`, for example by wrapping page operations in a `try...finally` block or using a helper context manager.
2. **Use `print_background=True` Deliberately:** Headless browsers omit CSS background colors and images by default when printing to PDF unless `print_background=True` is explicitly set.
3. **Avoid Slow External Assets:** If your template loads external fonts, images, or stylesheets over the internet, `wait_until="networkidle"` can slow down PDF generation or time out. Prefer inline CSS or locally served static files.
4. **Offload Heavy PDF Jobs:** Launching a browser per request consumes CPU and memory. For large documents or high traffic, consider generating PDFs asynchronously using background task workers (such as Celery or Django-Q) or reusing a long-lived browser instance.

---

## Project Structure

After implementing PDF generation with Playwright, your project structure looks like this:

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
|  |--templates/
|  |  |--users_pdf.html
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

- Install `playwright` and set up Chromium binaries
- Create a styled Django HTML template inside `<app>/templates/`
- Render Django templates dynamically to an HTML string using `render_to_string()`
- Convert HTML strings into A4 PDF bytes using headless Chromium and `page.pdf()`
- Serve generated PDFs inline from a Django view using `HttpResponse` and `application/pdf`
