FROM python:3.12-slim-bookworm
WORKDIR /app
RUN useradd -m app
COPY  --chown=app:app api.py .
USER app
ENTRYPOINT [ "python3", "api.py" ]
