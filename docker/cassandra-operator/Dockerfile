ARG GOLANG_BASE_IMAGE=golang:1.26.10

FROM ${GOLANG_BASE_IMAGE} AS builder

ENV GOTOOLCHAIN=local

ARG version

# Create a user so that operator can run as non-root
RUN useradd -u 999 cassandra-operator

WORKDIR /code

# Copy go.mod and go.sum separately to ensure we re-download dependencies only
# when these files change
COPY go.mod go.sum ./

# Fetch Go modules in a separate layer for better caching
RUN go mod download

COPY . ./

# Build binary
RUN cd cmd/manager \
    && CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build \
        -ldflags "-w -X main.version=${version}" \
        -o /tmp/cassandra-operator

# Build final image
# Preserve the existing certificate remediation.
FROM arczonesclusterextensions.azurecr.io/cassandra-operator/cassandra-operator@sha256:035e58952f3abb8cd6a6f76f62f96b935c6fe9c90505856a8959584f32814a86

COPY --from=builder /tmp/cassandra-operator /cassandra-operator
