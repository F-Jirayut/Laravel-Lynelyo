FROM php:8.4-cli

RUN apt-get update && apt-get upgrade -y && apt-get install -y \
    libpng-dev libjpeg62-turbo-dev libfreetype6-dev \
    zip unzip git curl libzip-dev libicu-dev libonig-dev \
    libpq-dev \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install pdo_pgsql mbstring zip exif pcntl gd intl

RUN pecl install redis && docker-php-ext-enable redis

COPY --from=composer:2.8 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www

COPY . .

RUN composer install --no-dev --optimize-autoloader

RUN chmod -R 775 storage bootstrap/cache

EXPOSE 8080

CMD php artisan serve --host=0.0.0.0 --port=${PORT:-8080}
