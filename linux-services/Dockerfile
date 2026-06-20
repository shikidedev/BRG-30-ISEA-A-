FROM alpine:latest

RUN apk update && apk add nginx openssh
RUN mkdir -p /run/ginx /run/sshd
RUN ssh-keygen -A

EXPOSE 80 22

CMD ["/bin/sh"]