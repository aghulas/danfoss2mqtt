ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base-python:3.12-alpine3.20
FROM ${BUILD_FROM}

WORKDIR /app

# Install pydanfoss-cloud[mqtt,local] (zero Home Assistant core dependency) from PyPI, pinned by version.
# The `local` extra (tinytuya) is the local tunnel the opt-in head schedule audit reads through.
# gcc + musl-dev are installed only during the pip build (for pycryptodome on musl/ARM64) and
# removed in the same layer to keep the final image small.
ARG PYDANFOSS_VERSION="0.13.0"
RUN apk add --no-cache gcc musl-dev \
    && pip install --no-cache-dir \
       "pydanfoss-cloud[mqtt,local]==${PYDANFOSS_VERSION}" \
    && apk del gcc musl-dev

COPY run.sh /run.sh
RUN chmod a+x /run.sh

CMD ["/run.sh"]
