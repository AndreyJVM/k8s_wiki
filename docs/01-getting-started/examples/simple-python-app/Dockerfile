FROM python:3.12-slim
RUN pip install --no-cache-dir reloading
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY . /app
EXPOSE 80
CMD ["python3", "server.py"]
