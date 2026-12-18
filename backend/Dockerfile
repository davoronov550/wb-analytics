# syntax=docker/dockerfile:1

# One image for every backend process: the API (default CMD), the Celery worker,
# Celery beat and one-off `manage.py` commands differ only in the command.

# --- Stage 1: dependencies ---------------------------------------------------
FROM python:3.12-slim AS builder

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# Only the manifest is copied, so editing code does not reinstall dependencies.
# `src/` is left empty on purpose: the code is copied into the runtime stage and
# imported from there (settings put /app/src on the import path).
WORKDIR /build
COPY pyproject.toml ./
RUN mkdir src && pip install ".[prod]"

# --- Stage 2: runtime --------------------------------------------------------
FROM python:3.12-slim AS runtime

# DEBUG is off unless asked for: settings then refuse to boot without a real
# DJANGO_SECRET_KEY, so a misconfigured deployment fails loudly.
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    DEBUG=false

RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --no-create-home app

WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY manage.py ./
COPY config ./config
COPY src ./src

# A throwaway value: settings need some key to load, collectstatic never uses it.
RUN DJANGO_SECRET_KEY=collectstatic-only python manage.py collectstatic --noinput

USER app
EXPOSE 8000

# The worker count comes from WEB_CONCURRENCY (gunicorn reads it itself).
CMD ["gunicorn", "config.wsgi:application", \
     "--bind", "0.0.0.0:8000", \
     "--worker-class", "gthread", \
     "--threads", "4", \
     "--worker-tmp-dir", "/dev/shm", \
     "--access-logfile", "-", \
     "--no-control-socket"]
