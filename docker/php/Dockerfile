FROM php:8.6.1-fpm-alpine
# mbstring is no longer bundled since PHP 8.6 (symfony/polyfill-mbstring hides that from composer);
# the loop fails the build if an extension is missing.
RUN set -ex \
	&& apk --no-cache add oniguruma oniguruma-dev \
	&& docker-php-ext-install pdo pdo_mysql mbstring \
	&& apk del oniguruma-dev \
	&& for ext in pdo_mysql mbstring; do php -m | grep -qx "$ext" || { echo "missing PHP extension $ext"; exit 1; }; done

WORKDIR /code
