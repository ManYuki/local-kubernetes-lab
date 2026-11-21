FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/nginx.conf
COPY index.html /usr/share/nginx/html/index.html

RUN chown -R nginx:nginx /usr/share/nginx/html /tmp

USER nginx
EXPOSE 7080

CMD ["nginx", "-g", "daemon off;"]
