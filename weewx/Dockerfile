ARG BUILD_FROM
FROM ${BUILD_FROM}

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Europe/Sofia

# Copy root filesystem
COPY rootfs /

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates curl gnupg \
        mysql-client wget \
        jq sudo \
        python3-configobj python3-cheetah python3-pil \
        python3-usb python3-serial python3-mysqldb \
        python3-ephem python3-pip \
        tzdata procps joe netbase \
    && ln -snf "/usr/share/zoneinfo/${TZ}" /etc/localtime \
    && echo "${TZ}" > /etc/timezone \
    && dpkg-reconfigure -f noninteractive tzdata \
    && rm -rf /var/lib/apt/lists/*

RUN install -d -m 0755 /etc/apt/keyrings \
    && curl -fsSL https://weewx.com/keys.html \
       | gpg --dearmor -o /etc/apt/keyrings/weewx.gpg \
    && curl -fsSL https://weewx.com/apt/weewx-python3.list \
       | sed "s|deb |deb [signed-by=/etc/apt/keyrings/weewx.gpg] |" \
       > /etc/apt/sources.list.d/weewx.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends weewx \
    && apt-get clean && rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir --break-system-packages \
        paho-mqtt eventlet python-socketio

RUN wget -qO /tmp/weewx-mqtt.zip \
        https://github.com/anastas78/weewx-mqtt/archive/refs/heads/ha-discovery.zip \
    && wget -qO /tmp/weewx-interceptor.zip \
        https://github.com/matthewwall/weewx-interceptor/archive/master.zip \
    && wget -qO /tmp/belcher.tgz \
        https://github.com/poblabs/weewx-belchertown/releases/download/weewx-belchertown-1.2/weewx-belchertown-release-1.2.tar.gz \
    && weectl extension install /tmp/weewx-mqtt.zip --yes \
    && weectl extension install /tmp/weewx-interceptor.zip --yes \
    && weectl extension install /tmp/belcher.tgz --yes \
    && weectl station reconfigure \
        --driver=weewx.drivers.simulator \
        --latitude=0 --longitude=0 --altitude=0,meter \
        --location=unknown --units=metric --no-prompt \
    && rm -f /tmp/weewx-mqtt.zip /tmp/weewx-interceptor.zip /tmp/belcher.tgz

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_REF
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="weewx" \
    io.hass.description="Full implementation of the weewx aplication for monitoring user weather station" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version="${BUILD_VERSION}" \
    maintainer="aharalampiev@gmail.com" \
    org.opencontainers.image.title="Weewx" \
    org.opencontainers.image.description="Weewx Hassio addon" \
    org.opencontainers.image.vendor="Anastas Haralampiev" \
    org.opencontainers.image.authors="Anastas Haralampiev <aharalampiev@gmail.com>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://addons.community" \
    org.opencontainers.image.source="https://github.com/anastas78/hassio-addons/" \
    org.opencontainers.image.documentation="https://github.com/anastas78/hassio-addons/README.md" \
    org.opencontainers.image.created="${BUILD_DATE}" \
    org.opencontainers.image.revision="${BUILD_REF}" \
    org.opencontainers.image.version="${BUILD_VERSION}"
