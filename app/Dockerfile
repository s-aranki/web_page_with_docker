FROM php:8.2-apache

RUN sed -i 's/Listen 80/Listen 5574/' /etc/apache2/ports.conf

RUN apt-get update && apt-get install -y \
    unzip \
    libzip-dev

RUN docker-php-ext-install mysqli pdo pdo_mysql

RUN a2enmod rewrite

RUN rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html

EXPOSE 5574