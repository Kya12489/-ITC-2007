FROM php:8.6-cli

WORKDIR /app

COPY . .

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

RUN composer install

CMD [ "php", "main.php" ]