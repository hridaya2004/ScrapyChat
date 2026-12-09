# syntax=docker/dockerfile:1
FROM python:3.13.18-slim-bookworm AS builder
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /bin/
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy

# Omit development dependencies
ENV UV_NO_DEV=1

# Disable Python downloads, because we want to use the system interpreter
# across both images. If using a managed Python version, it needs to be
# copied from the build image into the final image; see `standalone.Dockerfile`
# for an example.
ENV UV_PYTHON_DOWNLOADS=0

WORKDIR /app
# Only third-party deps: the app runs from /app/src and reads its version from APP_VERSION,
# so the project itself (and git for uv-dynamic-versioning) is never needed.
RUN --mount=type=cache,target=/root/.cache/uv \
    --mount=type=bind,source=apps/backend/uv.lock,target=uv.lock \
    --mount=type=bind,source=apps/backend/pyproject.toml,target=pyproject.toml \
    uv sync --locked --no-install-project

# Then, use a final image without uv
FROM python:3.13.18-slim-bookworm

ARG APP_VERSION=unknown
ENV APP_VERSION=${APP_VERSION}

# Setup a non-root user
RUN groupadd --system --gid 999 nonroot \
    && useradd --system --gid 999 --uid 999 --create-home nonroot

WORKDIR /app

# Copy the python packages from the builder
COPY --from=builder --chown=nonroot:nonroot /app/.venv /app/.venv

# Place executables in the environment at the front of the path
ENV PATH="/app/.venv/bin:$PATH"

# Copy only the application source
COPY --chown=nonroot:nonroot apps/backend/src /app/src

# Keeps Python from buffering stdout and stderr to avoid situations where
# the application crashes without emitting any logs due to buffering.
ENV PYTHONUNBUFFERED=1

USER nonroot

EXPOSE 8080

# Run the FastAPI application by default
CMD ["python", "-m", "src.main"]
