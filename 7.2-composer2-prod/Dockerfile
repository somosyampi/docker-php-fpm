# Agente New Relic fixo por arquitetura: no bump, os ARGs de cada uma mudam juntos.
# arm64: compilado do fonte com o patch do wraprec, daemon do pacote da mesma versão.
ARG NEWRELIC_VERSION=12.12.0.41
ARG NEWRELIC_COMMIT=cf77822cd783c43cf3f8bb2acc1caa22c49e23cb
ARG NEWRELIC_SHA256=148e8773fc80ffd4bafb3aed99e0c84d72c7e101152cf10b7fccbed15f71ea80
# amd64: binário oficial, sem o patch. A 12.12.0.41 oficial resolve funções para o
# wrapper errado em worker CLI longo no PHP < 7.4, então o amd64 fica na 12.10.0.39.
ARG NEWRELIC_AMD64_VERSION=12.10.0.39
ARG NEWRELIC_AMD64_SHA256=9e86e812479423d166e13e9902af9029f15cab889820cc569426c5bbeb271f2a
ARG PHPREDIS_VERSION=6.0.2
ARG PHPREDIS_SHA256=01aeccb0e14f897fe56f0509be6e6991ff0ad459f9d34e95e4556d02699b9a03

FROM debian:bookworm-slim AS sury

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl && \
    curl -fsSLo /tmp/debsuryorg-archive-keyring.deb https://packages.sury.org/debsuryorg-archive-keyring.deb && \
    dpkg -i /tmp/debsuryorg-archive-keyring.deb && \
    rm -f /tmp/debsuryorg-archive-keyring.deb && \
    echo "deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ bookworm main" \
        > /etc/apt/sources.list.d/php.list && \
    rm -rf /var/lib/apt/lists/*

FROM sury AS build

ARG TARGETARCH
ARG NEWRELIC_VERSION
ARG NEWRELIC_COMMIT
ARG PHPREDIS_VERSION
ARG PHPREDIS_SHA256

COPY newrelic-agent-wraprec-16bit.patch /nr-patch/newrelic-agent-wraprec-16bit.patch

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        autoconf build-essential git pkg-config \
        libpcre3-dev libprotobuf-c-dev protobuf-c-compiler php7.2-cli php7.2-dev && \
    mkdir -p /out /src/redis && \
    curl -fsSLo /tmp/redis.tgz "https://pecl.php.net/get/redis-${PHPREDIS_VERSION}.tgz" && \
    echo "${PHPREDIS_SHA256}  /tmp/redis.tgz" | sha256sum -c - && \
    tar xzf /tmp/redis.tgz -C /src/redis --strip-components=1 && \
    cd /src/redis && \
    phpize7.2 && \
    ./configure --with-php-config=php-config7.2 && \
    make -j"$(nproc)" && \
    cp modules/redis.so /out/redis.so && \
    if [ "$TARGETARCH" = "arm64" ]; then \
        git init -q /src/newrelic && \
        git -C /src/newrelic fetch -q --depth 1 https://github.com/newrelic/newrelic-php-agent.git "${NEWRELIC_COMMIT}" && \
        git -C /src/newrelic checkout -q FETCH_HEAD && \
        test "$(cat /src/newrelic/VERSION).${NEWRELIC_VERSION##*.}" = "${NEWRELIC_VERSION}" && \
        git -C /src/newrelic apply /nr-patch/newrelic-agent-wraprec-16bit.patch && \
        update-alternatives --set php /usr/bin/php7.2 && \
        update-alternatives --set php-config /usr/bin/php-config7.2 && \
        update-alternatives --set phpize /usr/bin/phpize7.2 && \
        make -C /src/newrelic -j"$(nproc)" agent OPTIMIZE=1 BUILD_NUMBER="${NEWRELIC_VERSION##*.}" && \
        cp /src/newrelic/agent/modules/newrelic.so /out/newrelic.so; \
    fi

FROM sury

ARG TARGETARCH
ARG NEWRELIC_VERSION
ARG NEWRELIC_SHA256
ARG NEWRELIC_AMD64_VERSION
ARG NEWRELIC_AMD64_SHA256

WORKDIR /app

ENV TZ=UTC

ENV PHP_MEMORY_LIMIT=512M
ENV PHP_UPLOAD_MAX_FILESIZE=10M
ENV PHP_POST_MAX_SIZE=10M
ENV PHP_OPCACHE_MEMORY_CONSUMPTION=256M
ENV PHP_OPCACHE_MAX_ACCELERATED_FILES=10000

ARG NEW_RELIC_ENABLED=true
ENV NEW_RELIC_ENABLED=$NEW_RELIC_ENABLED

RUN --mount=type=bind,from=build,source=/out,target=/tmp/build \
    apt-get update && \
    apt-get upgrade -y && \
    apt-get install -y --no-install-recommends \
        git imagemagick libmagickcore-6.q16-6-extra \
        php7.2-cli php7.2-fpm php7.2-bcmath php7.2-curl \
        php7.2-gd php7.2-imagick php7.2-intl php7.2-mbstring \
        php7.2-mysql php7.2-opcache php7.2-soap \
        php7.2-sqlite3 php7.2-xml php7.2-zip && \
    rm -rf /var/lib/apt/lists/* && \
    install -m 0644 /tmp/build/redis.so /usr/lib/php/20170718/redis.so && \
    echo "extension=redis.so" > /etc/php/7.2/mods-available/redis.ini && \
    phpenmod -v 7.2 redis && \
    phpdismod -v 7.2 calendar gettext shmop sockets sysvmsg sysvsem sysvshm wddx xsl && \
    cp /usr/lib/php/7.2/php.ini-production /etc/php/7.2/cli/php.ini && \
    cp /usr/lib/php/7.2/php.ini-production /etc/php/7.2/fpm/php.ini && \
    sed -i "s/^disable_functions = .*/disable_functions =/" /etc/php/7.2/cli/php.ini /etc/php/7.2/fpm/php.ini && \
    ln -s /usr/sbin/php-fpm7.2 /usr/local/sbin/php-fpm && \
    cd /tmp && \
    if [ "$TARGETARCH" = "amd64" ]; then \
        NEWRELIC_VERSION="${NEWRELIC_AMD64_VERSION}" && \
        NEWRELIC_SHA256="${NEWRELIC_AMD64_SHA256}"; \
    fi && \
    NEWRELIC_PKG="newrelic-php5-${NEWRELIC_VERSION}-linux" && \
    curl -fsS -o "${NEWRELIC_PKG}.tar.gz" \
        "https://download.newrelic.com/php_agent/archive/${NEWRELIC_VERSION}/${NEWRELIC_PKG}.tar.gz" && \
    echo "${NEWRELIC_SHA256}  ${NEWRELIC_PKG}.tar.gz" | sha256sum -c - && \
    tar xzf "${NEWRELIC_PKG}.tar.gz" && \
    rm -f "${NEWRELIC_PKG}.tar.gz" && \
    if [ "$TARGETARCH" = "amd64" ]; then \
        install -m 0755 "${NEWRELIC_PKG}/agent/x64/newrelic-20170718.so" /usr/lib/php/20170718/newrelic.so && \
        install -m 0755 "${NEWRELIC_PKG}/daemon/newrelic-daemon.x64" /usr/bin/newrelic-daemon; \
    else \
        install -m 0755 /tmp/build/newrelic.so /usr/lib/php/20170718/newrelic.so && \
        install -m 0755 "${NEWRELIC_PKG}/daemon/newrelic-daemon.aarch64" /usr/bin/newrelic-daemon; \
    fi && \
    install -d -m 0777 /var/log/newrelic && \
    echo "extension=newrelic.so" > /etc/php/7.2/mods-available/newrelic.ini && \
    phpenmod -v 7.2 newrelic && \
    rm -rf "/tmp/${NEWRELIC_PKG}"

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

COPY docker-php-entrypoint /usr/local/bin/docker-php-entrypoint
COPY docker.conf /etc/php/7.2/fpm/pool.d/zz-docker.conf
COPY www.conf /etc/php/7.2/fpm/pool.d/zz-www.conf
COPY yampi.ini /etc/php/7.2/cli/conf.d/zz-yampi.ini
COPY yampi.ini /etc/php/7.2/fpm/conf.d/zz-yampi.ini
COPY opcache.ini /etc/php/7.2/cli/conf.d/zz-opcache-recommended.ini
COPY opcache.ini /etc/php/7.2/fpm/conf.d/zz-opcache-recommended.ini
COPY newrelic.ini /etc/php/7.2/cli/conf.d/zz-newrelic.ini
COPY newrelic.ini /etc/php/7.2/fpm/conf.d/zz-newrelic.ini

RUN php -d newrelic.enabled=0 -m | grep -qx newrelic && \
    if [ "$TARGETARCH" = "amd64" ]; then expected="${NEWRELIC_AMD64_VERSION}"; else expected="${NEWRELIC_VERSION}"; fi && \
    test "$(php -d newrelic.enabled=0 -r 'echo phpversion("newrelic");')" = "${expected}" && \
    php-fpm -t

ENTRYPOINT ["docker-php-entrypoint"]

CMD ["php-fpm", "--allow-to-run-as-root", "--nodaemonize"]
