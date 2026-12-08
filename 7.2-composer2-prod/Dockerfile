FROM php:7.2-fpm-alpine

ARG TARGETARCH

# Agente New Relic fixo: no bump, os ARGs abaixo mudam juntos.
# O daemon e o instalador vêm do pacote oficial (NEWRELIC_VERSION, NEWRELIC_SHA256).
# O newrelic.so vem da release do fork somosyampi/newrelic-php-agent, que é a mesma
# versão com patches para worker CLI longo (Horizon) no PHP < 7.4: estouro do índice
# de 16 bits do wraprec e worker que fica mudo no NR quando a transação não começa
# (detalhes no YAMPI.md do fork). Cada arquitetura é conferida pelo seu sha256.
ARG NEWRELIC_VERSION=12.12.0.41
ARG NEWRELIC_SHA256=b93a0f11dc9a65ae8ca992dc8edd8db756591eccbdb74308f744840acde4e24f
ARG NEWRELIC_AGENT_RELEASE=v12.12.0.41-yampi.1
ARG NEWRELIC_AGENT_SHA256_AMD64=79a8485fe9552b9aed90193ae8b6b68817ff70b78e38bf29f372ece2c2c3749e
ARG NEWRELIC_AGENT_SHA256_ARM64=00e5567a6af1c3897f6e0938ca421cfb9d6874703969431d793c0730713c8550

WORKDIR /app

ENV TZ=UTC

ENV PHP_MEMORY_LIMIT=512M
ENV PHP_UPLOAD_MAX_FILESIZE=10M
ENV PHP_POST_MAX_SIZE=10M
ENV PHP_OPCACHE_MEMORY_CONSUMPTION=256M
ENV PHP_OPCACHE_MAX_ACCELERATED_FILES=10000

ARG NEW_RELIC_ENABLED=true
ENV NEW_RELIC_ENABLED=$NEW_RELIC_ENABLED

RUN apk upgrade --no-cache && \
    apk add --no-cache --update --virtual .build-deps \
        $PHPIZE_DEPS curl-dev freetype-dev \
        icu-dev imagemagick-dev libjpeg-turbo-dev \
        libpng-dev libsodium-dev libtool \
        libxml2-dev sqlite-dev && \
    apk add --no-cache --update \
        bind-tools curl git gnu-libiconv \
        imagemagick libsodium libgomp \
        libintl libzip-dev pcre \
        icu shadow && \
    pear update-channels && \
    pecl update-channels && \
    pecl install imagick timezonedb && \
    pecl install -o -f redis-6.0.2 && \
    pecl install -f libsodium && \
    docker-php-ext-configure gd \
        --with-jpeg-dir=/usr/lib \
        --with-freetype-dir=/usr/include/freetype2 && \
    docker-php-ext-enable imagick redis opcache timezonedb && \
    docker-php-ext-install -j$(nproc) \
        bcmath curl exif \
        gd iconv intl mysqli \
        pdo pdo_mysql pcntl \
        soap tokenizer \
        xml zip intl && \
    apk del -f .build-deps && \
    cp "/usr/local/etc/php/php.ini-production" "/usr/local/etc/php/php.ini" && \
    cd ~ && \
    NEWRELIC_PKG="newrelic-php5-${NEWRELIC_VERSION}-linux-musl" && \
    curl -fsS -o "${NEWRELIC_PKG}.tar.gz" \
        "https://download.newrelic.com/php_agent/archive/${NEWRELIC_VERSION}/${NEWRELIC_PKG}.tar.gz" && \
    echo "${NEWRELIC_SHA256}  ${NEWRELIC_PKG}.tar.gz" | sha256sum -c - && \
    tar xzf "${NEWRELIC_PKG}.tar.gz" && \
    rm -f "${NEWRELIC_PKG}.tar.gz" && \
    cd "${NEWRELIC_PKG}" && \
    NR_INSTALL_SILENT=true NR_INSTALL_USE_CP_NOT_LN=true ./newrelic-install install && \
    NEWRELIC_AGENT_SO="newrelic-20170718-${NEWRELIC_VERSION}-musl-${TARGETARCH}.so" && \
    case "${TARGETARCH}" in \
        amd64) NEWRELIC_AGENT_SHA256="${NEWRELIC_AGENT_SHA256_AMD64}" ;; \
        arm64) NEWRELIC_AGENT_SHA256="${NEWRELIC_AGENT_SHA256_ARM64}" ;; \
        *) echo "arquitetura sem agente: ${TARGETARCH}"; exit 1 ;; \
    esac && \
    curl -fsSL -o "/tmp/${NEWRELIC_AGENT_SO}" \
        "https://github.com/somosyampi/newrelic-php-agent/releases/download/${NEWRELIC_AGENT_RELEASE}/${NEWRELIC_AGENT_SO}" && \
    echo "${NEWRELIC_AGENT_SHA256}  /tmp/${NEWRELIC_AGENT_SO}" | sha256sum -c - && \
    install -m 0755 "/tmp/${NEWRELIC_AGENT_SO}" "$(php-config --extension-dir)/newrelic.so" && \
    rm -f "/tmp/${NEWRELIC_AGENT_SO}" && \
    if [ ! -f "${PHP_INI_DIR}/conf.d/newrelic.ini" ]; then \
        cp scripts/newrelic.ini.template "${PHP_INI_DIR}/conf.d/newrelic.ini"; \
    fi

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

COPY www.conf /usr/local/etc/php-fpm.d/zz-www.conf
COPY yampi.ini /usr/local/etc/php-fpm.d/zz-yampi.ini
COPY yampi.ini /usr/local/etc/php/conf.d/zz-yampi.ini
COPY opcache.ini /usr/local/etc/php/conf.d/zz-opcache-recommended.ini
COPY newrelic.ini /usr/local/etc/php/conf.d/zz-newrelic.ini

RUN php -d newrelic.enabled=0 -m | grep -qx newrelic && \
    test "$(php -d newrelic.enabled=0 -r 'echo phpversion("newrelic");')" = "${NEWRELIC_VERSION}"

CMD ["php-fpm", "--allow-to-run-as-root", "--nodaemonize"]
