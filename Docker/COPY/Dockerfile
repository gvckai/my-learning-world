FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginix/html/*
COPY qi/ /usr/share/nginx/html/
CMD ["nginx", "-g", "daemon off;"]
