# syntax=docker/dockerfile:1
FROM --platform=$BUILDPLATFORM golang:1.26-alpine AS app-builder
ARG TARGETOS TARGETARCH
WORKDIR /workspace
COPY . .
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -o cloud-connect-client

FROM alpine:latest
RUN apk add --no-cache nginx

COPY --from=app-builder /workspace/cloud-connect-client /usr/local/bin/cloud-connect-client
COPY nginx.conf.template /etc/nginx/nginx.conf.template

EXPOSE 8080
CMD ["/usr/local/bin/cloud-connect-client"]
