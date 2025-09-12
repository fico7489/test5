FROM php:8.4.12-fpm-alpine3.22

#Install composer
RUN wget -qO /usr/local/bin/composer https://getcomposer.org/download/2.8.8/composer.phar \
 && chmod +x /usr/local/bin/composer

#Install laravel
RUN composer global require laravel/installer
ENV PATH="${PATH}:/root/.composer/vendor/bin"

USER www-data




