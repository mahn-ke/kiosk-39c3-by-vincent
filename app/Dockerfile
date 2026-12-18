FROM node:24.24.0-alpine@sha256:deb5d6677935319519001805859a80efb24b45a7e9e291f574809f3b938eba6f

WORKDIR /app
COPY ./wwwroot /app

RUN apk add --no-cache curl \
    && npm i http-server

CMD ["npx", "http-server", "--port=3000"]
