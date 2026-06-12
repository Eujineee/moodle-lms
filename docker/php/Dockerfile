#docker/php/Dockerfile
FROM php:8.2-apache

RUN apt-get update && apt-get install -y \
    libpng-dev libjpeg-dev libfreetype6-dev libzip-dev \
    libicu-dev libxml2-dev libsodium-dev unzip git \
 && docker-php-ext-configure gd --with-freetype --with-jpeg \
 && docker-php-ext-install gd zip intl soap exif mysqli opcache sodium \
 && a2enmod rewrite

COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/
RUN install-php-extensions redis

# 무들 권장 PHP 설정
RUN { \
    echo "max_input_vars = 5000"; \
    echo "post_max_size = 256M"; \
    echo "upload_max_filesize = 256M"; \
    echo "memory_limit = 512M"; \
    echo "realpath_cache_size = 4096K"; \
    echo "realpath_cache_ttl = 600"; \
    echo "opcache.enable = 1"; \
    echo "opcache.memory_consumption = 256"; \
    echo "opcache.max_accelerated_files = 20000"; \
    echo "opcache.revalidate_freq = 60"; \
    echo "opcache.use_cwd = 1"; \
    echo "opcache.validate_timestamps = 1"; \
    echo "opcache.jit = 1255"; \
    echo "opcache.jit_buffer_size = 128M"; \
} > /usr/local/etc/php/conf.d/moodle.ini