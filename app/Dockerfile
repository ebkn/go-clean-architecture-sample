FROM golang:1.12.0-alpine3.9

WORKDIR /app

RUN apk update --no-cache \
  && apk add --no-cache \
    git

COPY go.mod .
COPY go.sum .

RUN go mod download

COPY . .
