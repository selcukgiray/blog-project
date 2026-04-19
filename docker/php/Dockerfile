# --- STAGE 1: Composer ---
FROM composer:latest as vendor
WORKDIR /app
COPY ./application/backend/composer.json ./application/backend/composer.lock ./
RUN composer install --no-dev --no-scripts --no-autoloader --ignore-platform-reqs

# --- STAGE 2: Final Image ---
FROM php:8.2-fpm-alpine

# Çalışma dizini
WORKDIR /var/www

# Alpine için gerekli sistem paketleri ve PHP uzantıları
RUN apk add --no-cache \
    libpng-dev \
    libzip-dev \
    zip \
    unzip \
    oniguruma-dev \
    $PHPIZE_DEPS

RUN docker-php-ext-install pdo_mysql mbstring zip bcmath gd

# Sadece gerekli vendor klasörünü ve kodları alıyoruz
COPY --from=vendor /app/vendor /var/www/vendor
COPY ./application/backend /var/www

# Laravel için autoload'u optimize et
COPY --from=vendor /usr/bin/composer /usr/bin/composer
RUN composer dump-autoload --optimize --no-dev

# Güvenlik: Yeni bir kullanıcı oluştur ve yetki ver
RUN addgroup -g 1000 www && adduser -u 1000 -G www -s /bin/sh -D www
RUN chown -R www:www /var/www
USER www

EXPOSE 9000
CMD ["php-fpm"]