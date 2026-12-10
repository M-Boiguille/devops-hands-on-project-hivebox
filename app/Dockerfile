FROM python:3.12-slim-bookworm
WORKDIR /app
COPY  --chown=app:app api.py .
COPY  --chown=app:app requirements.txt .
RUN pip install -r requirements.txt
RUN useradd -m app
USER app
ENTRYPOINT [ "python3", "api.py" ]
