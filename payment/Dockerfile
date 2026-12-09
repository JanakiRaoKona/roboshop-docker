FROM python:3.14 
WORKDIR /app 
COPY *.py .
COPY requirements.txt .
CMD ["gunicorn", "--config", "gunicorn.conf.py", "--no-control-socket", "payment:app"]

