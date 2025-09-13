FROM php:8.4.12-fpm-alpine3.22

#Install composer
RUN wget -qO /usr/local/bin/composer https://getcomposer.org/download/2.8.8/composer.phar \
    && chmod +x /usr/local/bin/composer
env COMPOSER_HOME="/usr/local/composer"
env COMPOSER_CACHE_DIR="$HOME/.composer/cache"

#Install laravel
RUN composer global require laravel/installer \
 && chmod +x /usr/local/composer/vendor/bin/laravel
ENV PATH="${PATH}:/usr/local/composer/vendor/bin"

USER www-data

