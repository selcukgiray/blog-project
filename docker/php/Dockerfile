# 1. Aşama: Bağımlılıkları Yükleme (Composer)
FROM composer:latest as build
WORKDIR /app
COPY . .
# Development paketlerini hariç tutarak bağımlılıkları kuruyoruz
RUN composer install --no-dev --optimize-autoloader --no-interaction

# 2. Aşama: Ana PHP İmajı
FROM php:8.3.6-fpm

# Sistem bağımlılıklarını kur
RUN apt-get update && apt-get install -y \
    libpng-dev \
    libonig-dev \
    libxml2-dev \
    zip \
    unzip \
    git \
    curl \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

# PHP eklentilerini kur
RUN docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd

# Çalışma dizini
WORKDIR /var/www

# Composer aşamasından gelen dosyaları kopyala
COPY --from=build /app /var/www

# Klasör izinlerini ayarla (Laravel için kritik)
# www-data kullanıcısına yazma yetkisi veriyoruz
RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache

# PHP-FPM'i başlat
EXPOSE 9000
CMD ["php-fpm"]