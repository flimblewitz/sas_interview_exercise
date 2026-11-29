FROM nginx:latest

COPY nginx.conf.template /etc/nginx/templates/default.conf.template

COPY website/ /usr/share/nginx/html/

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
