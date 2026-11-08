# Caching in Django using Redis

> [!NOTE]
> **Prerequisites:**
>
> 1. This guide assumes you have already configured environment variables using `django-environ`, created a custom user model, and populated demo users. If you haven't, complete the **[Configuring Environment Variables in Django](/docs/1_ENVIRONMENT_VARIABLES_SETUP.md)**, **[Creating a Custom User Model](/docs/5_CREATING_CUSTOM_USER_MODEL.md)**, and **[Custom Management Commands](/docs/6_CUSTOM_COMMANDS.md)** exercises before continuing.
> 2. **Database & Migrations Setup:** Django requires a configured database and applied migrations (such as user models and the `django_session` table) to query user records. Ensure database connection settings are configured in `.env` and run:
>    ```bash
>    python manage.py migrate
>    python manage.py create_demo_users
>    ```
> 3. **Redis Server:** A running Redis instance is required. You can install and start Redis on your machine, run it via Docker (`docker run -d -p 6379:6379 redis:5-alpine`), or use WSL on Windows:
>    ```bash
>    redis-server
>    ```
>    To verify your Redis server is running:
>    ```bash
>    redis-cli ping
>    # Expected response: PONG
>    ```

> [!IMPORTANT]
> **Redis Version Compatibility Notice:**
> At this point in the repository, **Redis 5.x** has been used along with protocol `2` (`RESP2`). If you are using a newer version of Redis (such as Redis 6.x, 7.x, or 8.x) or newer releases of `redis-py`, there might be minor changes in configuration (such as connection pool options, protocol support like RESP3, or SSL/TLS parameters) and usage. Ensure your configuration aligns with the Redis server version installed on your environment.

---

## What is Caching and Why is it Important?

Caching is the process of storing computed results, database queries, or rendered responses in a high-speed data storage layer (typically RAM) so that subsequent requests for the same data can be served significantly faster.

### Why Cache Database Queries?

In web applications, database queries (especially complex joins, aggregations, and filtered lookups) can become the primary performance bottleneck:
- **Disk & Network I/O:** Relational databases must read indices, fetch records from disk, and perform lock evaluations.
- **In-Memory Speed:** Redis stores data entirely in RAM, offering sub-millisecond retrieval times.
- **Reduced Database Load:** Caching frequently accessed data prevents repeated queries from overloading your primary database server.

---

## Why Use Redis and `django-redis`?

- **Redis (Remote Dictionary Server):** An open-source, in-memory key-value data store supporting rich data structures, expiration policies (TTL), and high concurrency.
- **`django-redis`:** A production-ready, feature-rich cache backend for Django that provides:
  - Full compatibility with Django's standard cache framework (`django.core.cache.cache`).
  - Connection pooling for efficient connection re-use.
  - Pluggable client classes and serialization mechanisms.
  - Direct access to the underlying Redis client when advanced commands are needed.

---

## Step-1: Install `django-redis`

Add `django-redis` to your project dependencies:

If you are using `uv`:

```bash
uv add django-redis
```

Or if you are using `pip`:

```bash
pip install django-redis
```

---

## Step-2: Configure Cache in Settings

Open `project/settings/local.py` and configure the `CACHES` dictionary using environment variables:

```python
CACHES = {
    "default": {
        "BACKEND": env("CACHE_BACKEND"),
        "LOCATION": env("CACHE_LOCATION"),
        "OPTIONS": {
            "CLIENT_CLASS": env("CACHE_CLIENT_CLASS"),
            "CONNECTION_POOL_KWARGS": {
                "protocol": env("CACHE_CLIENT_PROTOCOL"),
            },
        },
    }
}
```

### Configure Environment Variables

Add the corresponding configuration variables to your local `.env` file:

```env
CACHE_BACKEND="django_redis.cache.RedisCache"
CACHE_LOCATION="redis://127.0.0.1:6379/1"
CACHE_CLIENT_CLASS="django_redis.client.DefaultClient"
CACHE_CLIENT_PROTOCOL=2
```

### Breakdown of Settings:

- **`BACKEND`**: Uses `django_redis.cache.RedisCache` to route Django cache API calls to Redis.
- **`LOCATION`**: Connection string pointing to Redis (`redis://<host>:<port>/<db_index>`). Here `/1` isolates cached items in Redis database index 1.
- **`OPTIONS.CLIENT_CLASS`**: `django_redis.client.DefaultClient` provides standard caching behavior and connection pooling.
- **`OPTIONS.CONNECTION_POOL_KWARGS.protocol`**: Set to `2` (RESP2 protocol), which is compatible with Redis 5.x. *(Note: Newer Redis versions and redis-py drivers can support RESP3).*

---

## Step-3: Implement the Cache Performance View

Open `firstapp/views.py` and define an endpoint that benchmarks database query execution versus Redis cache retrieval:

```python
import logging
import time
from coreapp.models import CustomUser
from django.core.cache import cache
from django.http import JsonResponse
from rest_framework.decorators import api_view


@api_view(["GET"])
def cache_usage(request):
    logger = logging.getLogger(__name__)

    cache_key = "test_cache_key"

    # 1. Measure database query execution time
    start_time = time.perf_counter()

    users = list(CustomUser.objects.filter(is_superuser=False).values())

    end_time = time.perf_counter()

    db_time = end_time - start_time

    # 2. Store evaluated data in Redis with a 5-minute timeout (300 seconds)
    cache.set(cache_key, users, timeout=300)

    # 3. Measure cache retrieval time
    start_time = time.perf_counter()

    cached_users = cache.get(cache_key)

    end_time = time.perf_counter()

    cache_time = end_time - start_time

    logger.info(f"Database execution time: {db_time:.6f} seconds")
    logger.info(f"Cache retrieval time: {cache_time:.6f} seconds")

    improvement = (
        ((db_time - cache_time) / db_time) * 100
        if db_time > 0 else 0
    )

    return JsonResponse({
        "users": cached_users,
        "performance": {
            "database_time_seconds": round(db_time, 6),
            "cache_time_seconds": round(cache_time, 6),
            "time_saved_seconds": round(db_time - cache_time, 6),
            "improvement_percentage": round(improvement, 2),
        }
    })
```

---

## Step-4: What is Happening Here?

### 1. Evaluating Querysets Before Caching

```python
users = list(CustomUser.objects.filter(is_superuser=False).values())
```

Django QuerySets are lazy by default; wrapping the query in `list()` forces immediate database evaluation so the resulting list of dictionaries can be serialized and stored in Redis.

### 2. Storing Data in Redis (`cache.set`)

```python
cache.set(cache_key, users, timeout=300)
```

- `cache_key`: A unique identifier string for the cached item (`"test_cache_key"`).
- `users`: The Python data structure to store. `django-redis` automatically pickles and serializes it.
- `timeout=300`: The TTL (Time-To-Live) in seconds. After 5 minutes, Redis automatically evicts the key to prevent stale data.

### 3. Retrieving Data from Redis (`cache.get`)

```python
cached_users = cache.get(cache_key)
```

Fetches the cached data directly from Redis in-memory storage without hitting the PostgreSQL database.

### 4. Precision Timing with `time.perf_counter()`

Using `time.perf_counter()` captures high-resolution float timestamps to measure microsecond-level execution times.

### 5. Logging and Performance Metric Calculation

The view calculates the time saved and performance improvement percentage:
$$\text{Improvement} = \frac{\text{Database Time} - \text{Cache Time}}{\text{Database Time}} \times 100$$
The results are logged to the console using the configured Django logger and returned in the JSON response.

---

## Step-5: Register the URL Route

Open `project/urls.py` and register the `cache-usage/` route:

```python
from django.contrib import admin
from django.urls import path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView
from firstapp import views

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/docs", SpectacularSwaggerView.as_view(url_name="schema"), name="docs"),
    path("api/schema", SpectacularAPIView.as_view(), name="schema"),
    # Cache endpoint
    path("cache-usage/", views.cache_usage, name="cache_usage"),
    path("generate-qrcode/", views.generate_qrcode, name="generate_qrcode"),
    path("generate-barcode/", views.generate_barcode, name="generate_barcode"),
    path("get-data/", views.get_data, name="get_data"),
    path("post-data/", views.post_data, name="post_data"),
    path("send-email/", views.send_email_to_user, name="send_email_to_user"),
    path("logging-message/", views.logging_message, name="logging_message"),
]
```

---

## Step-6: Running and Testing

### 1. Ensure Redis is Running

In your terminal or Redis host, verify connection:

```bash
redis-cli ping
```

Expected output:

```text
PONG
```

### 2. Start the Development Server

```bash
uv run manage.py runserver
```

### 3. Call the Cache Endpoint

Open your browser or make a GET request using curl or an API client:

```text
http://127.0.0.1:8000/cache-usage/
```

### 4. Example JSON Response

```json
{
  "users": [
    {
      "id": 1,
      "username": "User 1",
      "email": "user1@example.com",
      "phone_number": "9876543210",
      "country": "India"
    },
    {
      "id": 2,
      "username": "User 2",
      "email": "user2@example.com",
      "phone_number": "9876543211",
      "country": "India"
    },
    {
      "id": 3,
      "username": "User 3",
      "email": "user3@example.com",
      "phone_number": "9876543212",
      "country": "India"
    }
  ],
  "performance": {
    "database_time_seconds": 0.003412,
    "cache_time_seconds": 0.000452,
    "time_saved_seconds": 0.00296,
    "improvement_percentage": 86.75
  }
}
```

### 5. Inspect Keys in Redis

You can inspect the cached key directly from the Redis CLI:

```bash
redis-cli -n 1
```

```text
127.0.0.1:6379[1]> KEYS *
1) ":1:test_cache_key"

127.0.0.1:6379[1]> TTL ":1:test_cache_key"
(integer) 284
```

---

## Best Practices for Caching in Django

1. **Set Explicit Timeouts (TTL):** Never store cache items indefinitely without expiration unless they are strictly static. Setting timeouts prevents memory leaks and eventual data staleness.
2. **Invalidate on Write:** When users update or delete database records, invalidate or refresh the cache:
   ```python
   cache.delete("test_cache_key")
   ```
3. **Use Meaningful Cache Keys:** Prefix keys with application names or object identifiers (e.g., `user:profile:10`).
4. **Be Mindful of Redis Versions:** When deploying to different environments, verify that your Redis server and `redis-py` client protocols match (e.g. RESP2 in Redis 5.x vs RESP3 in newer versions).

---

## Project Structure

After configuring Redis caching, your project structure looks like this:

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

- Install and configure `django-redis` with Django's cache framework
- Manage Redis cache settings and protocol options through environment variables
- Handle compatibility considerations when using Redis 5.x versus newer releases
- Cache database query results with an expiration timeout (`cache.set`)
- Retrieve cached results rapidly from memory (`cache.get`)
- Measure latency differences and performance gains between database execution and RAM cache lookups
