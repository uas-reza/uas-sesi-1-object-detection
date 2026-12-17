FROM python:3.10-slim

ENV PYTHONUNBUFFERED=1 PORT=8000
RUN useradd -m -u 1000 appuser
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
USER appuser
EXPOSE 8000

HEALTHCHECK --interval=15s --timeout=5s --retries=3 --start-period=15s \
  CMD python -c "import urllib.request as u; u.urlopen('http://127.0.0.1:8000/health', timeout=4)"

CMD ["gunicorn", "-b", "0.0.0.0:8000", "-w", "2", "app:app"]
