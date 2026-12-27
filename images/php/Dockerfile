# Envoryx PHP runtime image.
#
# Based on the official php:<version>-fpm image with all extensions Envoryx offers
# compiled in but NOT enabled. Envoryx enables them per project through the generated
# /usr/local/etc/php/conf.d/zz-envoryx.ini (extension=... lines), so toggling an
# extension in the UI never requires a rebuild.
#
# Build: docker build --build-arg PHP_VERSION=8.4 -t ghcr.io/envoryx/envoryx-php:8.4 images/php
# Pre-release versions use a different upstream tag and may lack extensions, e.g.
# --build-arg BASE_TAG=8.6-rc --build-arg MISSING_EXTENSIONS="mongodb imagick ..." (see below).
ARG PHP_VERSION=8.4
ARG BASE_TAG=${PHP_VERSION}
# Node.js LTS for the build steps PHP applications run next to PHP (see below).
ARG NODE_VERSION=24
FROM node:${NODE_VERSION}-bookworm-slim AS node

# Not ADD, which has no retry: one 503 from GitHub failed the build (2026-12-27). A stage of its
# own, as runtime-images.yml runs it without the cache to get the current releases; COPY goes
# by content, so the extensions are only recompiled when the installer changed.
FROM composer:2 AS downloads
RUN set -eux; \
    curl -fsSL --retry 5 --retry-all-errors -o /install-php-extensions https://github.com/mlocati/docker-php-extension-installer/releases/latest/download/install-php-extensions; \
    curl -fsSL --retry 5 --retry-all-errors -o /wp https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar; \
    chmod 0755 /install-php-extensions /wp

FROM php:${BASE_TAG}-fpm

ARG PHP_VERSION
ARG BASE_TAG
LABEL org.opencontainers.image.title="Envoryx PHP ${PHP_VERSION}" \
      org.opencontainers.image.source="https://github.com/envoryx/envoryx" \
      org.opencontainers.image.documentation="https://github.com/envoryx/envoryx/blob/main/images/SOURCES.md" \
      envoryx.runtime="php" \
      envoryx.runtime.version="${PHP_VERSION}"

# Extensions that can be toggled per project (keep in sync with internal/runtime/catalog.go).
ENV ENVORYX_PHP_EXTENSIONS="mysqli pdo_mysql pdo_pgsql mongodb gd intl zip bcmath opcache imagick redis memcached amqp xdebug"

# PHP 7.4 and 8.0 run on Debian 11, whose security updates are gone from deb.debian.org
# since its LTS ended; apt then fetched them from snapshot.debian.org, which answered 503
# and 504 for hours (2026-11-02 and 2026-11-06). archive.debian.org has the same packages.
RUN . /etc/os-release; \
    if [ "${VERSION_CODENAME}" = bullseye ]; then sed -i 's#http://deb.debian.org#http://archive.debian.org#' /etc/apt/sources.list; fi

COPY --from=downloads /install-php-extensions /usr/local/bin/

# The extensions this version's image may lack, from "missingExtensions" in
# internal/runtime/php_versions.json (php-images.yml passes them). Envoryx refuses to switch
# those on, so any other extension that fails to build fails the image.
ARG MISSING_EXTENSIONS=""

# Extensions are installed one by one so a single incompatible extension is identifiable.
# Skipped ones are listed in /etc/envoryx/missing-extensions.
RUN set -eux; \
    mkdir -p /etc/envoryx; : > /etc/envoryx/missing-extensions; \
    # PECL and GitHub time out now and then (pecl.php.net answered 504 on 2026-10-20 and failed
    # most versions' builds), and so does snapshot.debian.org, where apt fetches the build
    # libraries of 7.4 and 8.0 (503 on 2026-11-02). A failed download is retried, a failed
    # build isn't.
    ipe() { \
        for try in 1 2 3; do \
            rc=0; install-php-extensions "$@" > /tmp/ipe.log 2>&1 || rc=$?; cat /tmp/ipe.log; \
            [ "${rc}" = 0 ] && return 0; \
            grep -qiE 'download failed|cannot download|could not download|could not resolve host|connection timed out|gateway time-?out|HTTP/[0-9.]+ 50[234]|failed to fetch .* 50[234] ' /tmp/ipe.log || return "${rc}"; \
            [ "${try}" = 3 ] || { echo "Download failed, trying $* again in 30 s"; sleep 30; }; \
        done; \
        return "${rc}"; \
    }; \
    # Always on (BuiltIn in internal/runtime/catalog.go), but not every upstream image compiles
    # them in: php:8.6-rc dropped mbstring, and none has exif (WordPress, Drupal and TYPO3 read
    # photo orientation with it), nor pcntl (Laravel's queue:work timeouts, Horizon and
    # Symfony Messenger's signal handling). First, as pickle (PECL builds) needs mbstring;
    # libonig-dev by hand, as the installer knows no build dependencies for unreleased versions.
    if ! php -m | grep -qix mbstring; then apt-get update; apt-get install -y --no-install-recommends libonig-dev; fi; \
    for ext in mbstring curl pdo_sqlite exif pcntl; do php -m | grep -qix "${ext}" || ipe "${ext}"; done; \
    for ext in ${ENVORYX_PHP_EXTENSIONS}; do \
        # mongodb 2.6 needs PHP 8.2; the installer picks the last fitting release only up to 8.0.
        case "${PHP_VERSION}:${ext}" in 8.1:mongodb) release=mongodb-2.5.11;; *) release="${ext}";; esac; \
        if ! ipe "${release}"; then \
            echo "${ext}" >> /etc/envoryx/missing-extensions; \
            case " ${MISSING_EXTENSIONS} " in \
                *" ${ext} "*) echo "WARNING: ${ext} not available for PHP ${PHP_VERSION}, skipping (listed in php_versions.json)";; \
                *) echo "ERROR: ${ext} failed to build for PHP ${PHP_VERSION}; fix it or add it to missingExtensions in php_versions.json"; exit 1;; \
            esac; \
        elif case " ${MISSING_EXTENSIONS} " in *" ${ext} "*) true;; *) false;; esac; then \
            echo "NOTE: ${ext} builds for PHP ${PHP_VERSION} now; drop it from missingExtensions in php_versions.json"; \
        fi; \
    done; \
    # Compiled in, but disabled by default: Envoryx's per-project ini enables what is selected.
    # The installer names some inis xx-php-ext-* (memcached) to load them after their dependencies.
    for ext in ${ENVORYX_PHP_EXTENSIONS}; do rm -f "/usr/local/etc/php/conf.d/docker-php-ext-${ext}.ini" "/usr/local/etc/php/conf.d/xx-php-ext-${ext}.ini"; done; \
    # Tools used by project actions.
    apt-get update; \
    # git/unzip/ssh for actions; socat relays SSH port forwards to the IDE backend on 127.0.0.1;
    # procps + X libs let JetBrains Gateway run its IDE backend here.
    # msmtp delivers mail() to Mailpit; Envoryx sets sendmail_path only while Mailpit is on.
    # No msmtp-mta: without Mailpit /usr/sbin/sendmail stays missing and mail() returns false.
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends git unzip openssh-client socat procps libfreetype6 fontconfig libxi6 libxrender1 libxtst6 libxext6 msmtp; \
    rm -rf /var/lib/apt/lists/* /tmp/ipe.log; \
    php -m

# Tools CMSs and frameworks expect on the server.
# - imagemagick: TYPO3 resizes and crops through the convert/magick binaries, not the imagick
#   extension.
# - Locales: TYPO3 site configs set e.g. locale: en_US.UTF-8, and setlocale() fails for anything
#   the image does not have. A few common ones, all would be over 200 MB.
# - Database clients for drush sql:*, artisan db, wp db and deploy scripts. pg_dump refuses
#   servers newer than itself, so psql comes from the PostgreSQL apt repository (newest major);
#   images whose Debian that repository no longer serves get the distribution's client.
# - rsync for rsync over SSH.
# - jq: Shopware's build scripts read the plugins' package requirements with it.
RUN set -eux; \
    apt-get update; \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends imagemagick locales default-mysql-client rsync jq; \
    printf '%s UTF-8\n' en_US.UTF-8 en_GB.UTF-8 de_DE.UTF-8 de_AT.UTF-8 de_CH.UTF-8 fr_FR.UTF-8 es_ES.UTF-8 it_IT.UTF-8 nl_NL.UTF-8 pt_BR.UTF-8 pl_PL.UTF-8 > /etc/locale.gen; \
    locale-gen; \
    . /etc/os-release; \
    curl -fsSL --retry 5 --retry-all-errors -o /usr/share/keyrings/pgdg.asc https://www.postgresql.org/media/keys/ACCC4CF8.asc; \
    echo "deb [signed-by=/usr/share/keyrings/pgdg.asc] https://apt.postgresql.org/pub/repos/apt ${VERSION_CODENAME}-pgdg main" > /etc/apt/sources.list.d/pgdg.list; \
    if apt-get update && pg=$(apt-cache search --names-only '^postgresql-client-[0-9]+$' | sed 's/ .*//' | sort -t- -k3 -n | tail -n1) && [ -n "${pg}" ]; then \
        apt-get install -y --no-install-recommends "${pg}"; \
    else \
        rm /etc/apt/sources.list.d/pgdg.list; apt-get update; apt-get install -y --no-install-recommends postgresql-client; \
    fi; \
    # The MariaDB client checks server certificates by default, which fails against MySQL's and
    # MariaDB's self-signed ones. The database sits on the project's own network.
    mkdir -p /etc/mysql/conf.d; printf '[client]\nssl-verify-server-cert = off\n' > /etc/mysql/conf.d/zz-envoryx.cnf; \
    rm -rf /var/lib/apt/lists/*; \
    convert -version; psql --version; mysql --version; mysqldump --version; rsync --version | head -n1; jq --version; php -m | grep -ix exif; php -m | grep -ix pcntl

COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

# Node.js with npm, pnpm and yarn: Shopware builds its administration and storefront with
# bin/build-*.sh and bin/watch-*.sh, which call php and npm in the same container, and
# Laravel's Vite, Drupal and TYPO3 themes or WordPress block builds run npm in the project
# directory. A Node service of the project still runs dev servers; this is for the
# terminal and the actions. The official image's binaries are the nodejs.org builds, which
# run on any of the PHP images' Debian releases. Corepack as in the Node image, but only
# yarn is fetched up front (4 MB): pnpm's native binary would add 60 MB to every PHP image
# for what the PHP stacks rarely use, and Corepack fetches it on its first run.
COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules /usr/local/lib/node_modules
ENV COREPACK_HOME=/usr/local/lib/corepack \
    COREPACK_ENABLE_DOWNLOAD_PROMPT=0 \
    NPM_CONFIG_UPDATE_NOTIFIER=false
RUN set -eux; \
    ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm; \
    ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx; \
    npm install -g corepack@latest; \
    corepack enable; \
    corepack prepare yarn@stable --activate; \
    node --version; npm --version; yarn --version; \
    chmod -R a+rwX "$COREPACK_HOME"; \
    rm -rf /root/.npm
# WP-CLI as wp; the weekly image build picks up new releases.
COPY --from=downloads /wp /usr/local/bin/wp

WORKDIR /var/www/html
