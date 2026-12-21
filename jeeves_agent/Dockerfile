# Built by HA's BuildKit actions (.github/workflows/build-app.yaml), which pass
# BUILD_ARCH (amd64 or aarch64) and BUILD_VERSION. The per-arch base is the same
# one the retired build.yaml named, so the runtime image doesn't change (SW-162).
ARG BUILD_ARCH=amd64
ARG BUILD_FROM=ghcr.io/home-assistant/${BUILD_ARCH}-base-python:3.13-alpine3.21
FROM ${BUILD_FROM}

WORKDIR /app

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

COPY requirements.txt .
RUN uv pip install --system --no-cache -r requirements.txt

# The builder passes BUILD_VERSION; declaring it here invalidates the cache on a version bump.
ARG BUILD_VERSION=unknown
COPY jeeves/ ./jeeves/
COPY entrypoint.py ./

COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
