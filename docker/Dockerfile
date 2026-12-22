FROM php:8.5-apache AS base

ADD https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions /usr/local/bin/
RUN chmod +x /usr/local/bin/install-php-extensions

RUN apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends postgresql-client && \
    rm -rf /var/lib/apt/lists/*

RUN install-php-extensions pdo_pgsql gd zip bcmath

RUN a2enmod ssl rewrite

COPY docker/configs/testware.conf /etc/apache2/sites-available/000-default.conf
COPY docker/configs/testware-tls.conf /etc/apache2/conf-available/testware-tls.conf
COPY docker/configs/custom.ini /usr/local/etc/php/conf.d/custom.ini

RUN mkdir -p /etc/apache2/tls-enabled && a2enconf testware-tls

# --- Composer Stage ---
FROM base AS composer

RUN install-php-extensions @composer

WORKDIR /var/www/html

COPY composer.json composer.lock ./
COPY database/ database/

RUN composer install --no-interaction --no-dev --optimize-autoloader --no-scripts

COPY --exclude=docker \
    --exclude=node_modules \
    --exclude=vendor \
    --exclude=.git \
    . .

RUN composer run-script post-autoload-dump --no-interaction

# --- Final Stage ---
FROM base AS final

WORKDIR /var/www/html

COPY --from=composer --chown=root:root /var/www/html .

RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache && \
    chmod -R ug+rwX /var/www/html/storage /var/www/html/bootstrap/cache

USER www-data

EXPOSE 80 443
