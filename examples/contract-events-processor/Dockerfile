FROM golang:1.26.1-alpine AS builder

WORKDIR /build

COPY go.mod go.sum ./
RUN go mod download

COPY . .

ARG TARGETARCH
RUN CGO_ENABLED=0 GOOS=linux GOARCH=${TARGETARCH:-amd64} \
    go build -trimpath -ldflags="-s -w" \
    -o /out/contract-events-processor .

FROM gcr.io/distroless/static-debian12:nonroot

ARG VERSION=dev
ARG COMMIT_SHA=unknown

COPY --from=builder /out/contract-events-processor /contract-events-processor

LABEL org.opencontainers.image.title="Contract Events Processor" \
      org.opencontainers.image.description="Extracts Stellar contract events from ledgers" \
      org.opencontainers.image.source="https://github.com/withObsrvr/flowctl-sdk" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${COMMIT_SHA}" \
      org.opencontainers.image.licenses="MIT" \
      io.flowctl.component.type="processor" \
      io.flowctl.component.api-version="v1"

EXPOSE 50051 8088

ENTRYPOINT ["/contract-events-processor"]
