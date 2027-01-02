FROM node:26.15.1-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33

WORKDIR /app
COPY ./wwwroot /app

RUN apk add --no-cache curl \
    && npm i http-server

CMD ["npx", "http-server", "--port=3000"]
