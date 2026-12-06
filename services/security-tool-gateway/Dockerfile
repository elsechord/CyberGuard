FROM python:3.15.2-slim-bookworm@sha256:498829c717b1e59fc42f0e7865eafe4e04ca0f70a3769d4ae70ba218df54507c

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
COPY services/security-tool-gateway/app ./app
COPY cyberguard_investigation ./cyberguard_investigation
COPY services/security-tool-gateway/entrypoint.py ./

RUN useradd --system --uid 10001 --create-home cyberguard \
    && mkdir -p /data \
    && chown -R cyberguard:cyberguard /data /app
USER 10001

EXPOSE 8080
CMD ["python", "entrypoint.py"]
