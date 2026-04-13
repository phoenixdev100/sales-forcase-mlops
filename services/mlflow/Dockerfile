FROM python:3.9.17-slim

ARG MLFLOW_PORT=$MLFLOW_PORT

# Install build dependencies
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        build-essential \
        git \
        libpq-dev \
        && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

EXPOSE $MLFLOW_PORT

# MLFLOW_ARTIFACT_ROOT must be mounted/accessible for all mlflow server and clients
CMD mlflow server \
    --host 0.0.0.0 --port ${MLFLOW_PORT} \
    --backend-store-uri ${BACKEND_STORE_URI} \
    --default-artifact-root file://${MLFLOW_ARTIFACT_ROOT} \
    --serve-artifacts