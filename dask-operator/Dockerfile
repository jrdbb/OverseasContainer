# Custom dask-kubernetes-operator image based on Python 3.13
# (the official image ghcr.io/dask/dask-kubernetes-operator uses python:3.12)
FROM python:3.13

ARG VERSION=2026.3.0

# Install dask-kubernetes (operator + kopf controller) from PyPI
RUN pip install --no-cache-dir dask-kubernetes==${VERSION}

# Add non-root user
RUN useradd -s /bin/bash dask

# Run container as non-root
USER 1000

# Start operator
ENTRYPOINT ["/usr/local/bin/kopf", "run", "-m", "dask_kubernetes.operator.controller"]
CMD ["--liveness=http://0.0.0.0:8080/healthz", "--verbose", "--all-namespaces"]
