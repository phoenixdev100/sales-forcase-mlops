FROM python:3.9.17-slim

ARG FORECAST_SERVICE_PORT=$FORECAST_SERVICE_PORT

# Install build dependencies (needed for prophet/pystan)
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        build-essential \
        g++ \
        && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt /service/requirements.txt

RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r /service/requirements.txt

COPY app/ /service/app/

EXPOSE $FORECAST_SERVICE_PORT

WORKDIR /service/app

CMD gunicorn main:app --workers 1 --worker-class uvicorn.workers.UvicornWorker --bind 0.0.0.0:${FORECAST_SERVICE_PORT}