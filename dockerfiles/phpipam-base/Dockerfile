# phpIPAM common OS image layer

FROM alpine:3.25

RUN addgroup -g 200 apache && adduser -h /var/www -g apache -s /sbin/nologin -G apache -S -D -H -u 200 apache

RUN apk upgrade --no-cache \
    && apk add --no-cache tini tzdata alpine-conf mariadb-client \
       php84 php84-cli php84-pear php84-phar php84-pdo_mysql php84-json php84-session php84-gmp php84-gd php84-sockets php84-gettext php84-mbstring \
       php84-ctype php84-ldap php84-curl php84-snmp php84-openssl php84-simplexml php84-pcntl php84-iconv php84-opcache php84-posix php84-dom php84-xmlwriter\
       iputils fping \
       apache2 apache2-ssl php84-apache2 \
       ca-certificates \
    && ln -s /usr/bin/php84 /usr/bin/php

COPY root/ /
