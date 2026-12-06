FROM python:3.12.14-slim-bookworm@sha256:782412e85d0f0984994c290652577d4018aff08145c85b262bb63dc0c7522254

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

# apt-get upgrade pulls current Debian security fixes 鈥?the pinned
# base image lags and Trivy fails the build on stale packages.
# libpcre2-8-0 stays unpinned for DLA-4772-1 (CVE-2026-86145/89157/
# 89161) so point-release removals cannot 404; drop this layer on
# the next base digest bump.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && apt-get install -y --no-install-recommends libpcre2-8-0 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY services/requirements.lock ./
RUN pip install --no-cache-dir --require-hashes -r requirements.lock \
    && pip check
COPY services/operations-console/app ./app
COPY services/operations-console/entrypoint.py ./

# All mutable state lives under /data so the container tolerates a read-only
# root filesystem; uid 10003 keeps the console distinct from the gateway (10001)
# and the executor (10002).
RUN useradd --system --uid 10003 --create-home cyberguard \
    && mkdir -p /data \
    && chown -R cyberguard:cyberguard /data /app
USER 10003

EXPOSE 8080
CMD ["python", "entrypoint.py"]
