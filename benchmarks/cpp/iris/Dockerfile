# =============================================================================
# WFB benchmark image: IRIS gateway (plain_text, json_aggregate, static_files).
# Source is pulled from the public IRIS repository at a pinned ref.
# =============================================================================
FROM ubuntu:24.04 AS build

ARG IRIS_REPO=https://github.com/Cobra007-star-source/IRIS.git
ARG IRIS_REF=v0.2.0-wfb

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
        g++ cmake make git ca-certificates libpq-dev \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /src
RUN git clone --depth 1 --branch "${IRIS_REF}" "${IRIS_REPO}" .

RUN cmake -B build -DCMAKE_BUILD_TYPE=Release \
        -DIRIS_BUILD_GATEWAY=ON -DIRIS_PROFILE=racing -DIRIS_BUILD_DB=ON \
        -DIRIS_BUILD_EXAMPLES=OFF -DIRIS_BUILD_BENCHMARKS=OFF \
        -DIRIS_BUILD_TESTS=OFF -DIRIS_BUILD_SIMDJSON=OFF -DIRIS_BUILD_BOWTIE=OFF \
 && cmake --build build --target iris-wfb-gw -j "$(nproc)"

FROM ubuntu:24.04
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl libpq5 \
 && rm -rf /var/lib/apt/lists/*

WORKDIR /app
COPY --from=build /src/build/gateway/iris-wfb-gw /app/iris-wfb-gw
COPY benchmarks_data /app/benchmarks_data

ENV PORT=8080
ENV DATA_DIR=/app/benchmarks_data

EXPOSE 8080
HEALTHCHECK --interval=5s --timeout=3s --retries=3 \
  CMD curl --fail "http://localhost:${PORT}/health" || exit 1

CMD ["/app/iris-wfb-gw", "--port", "8080", "--data-dir", "/app/benchmarks_data", "--db-pool", "8"]
