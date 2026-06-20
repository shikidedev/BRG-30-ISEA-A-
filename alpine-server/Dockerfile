FROM alpine:latest

RUN apk update && apk add --no-cache nginx openssh

RUN mkdir -p /run/nginx /run/sshd
RUN ssh-keygen -A

COPY index.html /var/www/localhost/htdocs/index.html
COPY default.conf /etc/nginx/http.d/default.conf
COPY start.sh /start.sh


RUN adduser -D enrico && echo "enrico:123" | chpasswd

RUN chmod +x /start.sh


EXPOSE 80 22

CMD ["/start.sh"]

