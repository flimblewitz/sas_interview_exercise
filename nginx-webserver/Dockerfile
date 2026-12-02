FROM nginx:latest

ARG API_ADDRESS
ARG API_PORT
ENV API_ADDRESS=${API_ADDRESS}
ENV API_PORT=${API_PORT}

COPY nginx.conf.template /etc/nginx/templates/default.conf.template

COPY website/ /usr/share/nginx/html/

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
