FROM php:8.4.12-fpm-alpine3.22

#Install composer
RUN wget -qO /usr/local/bin/composer https://getcomposer.org/download/2.8.8/composer.phar \
    && chmod +x /usr/local/bin/composer
ENV COMPOSER_HOME="/usr/local/composer"
ENV COMPOSER_CACHE_DIR="~/.composer/cache"

#Install laravel
RUN composer global require laravel/installer \
    && chmod +x /usr/local/composer/vendor/bin/laravel
ENV PATH="${PATH}:/usr/local/composer/vendor/bin"

# Change www-data to 1000:1000
RUN addgroup -g 1000 -S host-group \
    && adduser -u 1000 -G host-group -D host-user \
    && addgroup www-data host-group

#set www-data user for php processes
USER www-data
