# lisenet/openvpn is amd64-only; this installs the parts of it the scripts
# use (openssl came in via easy-rsa there) so the image builds on arm64 too.
FROM alpine:3.24

# hadolint ignore=DL3018
RUN apk add --no-cache \
            openvpn \
            openssl \
            iptables \
            bash \
            curl \
            tzdata \
            supervisor && \
    rm -rf /var/cache/apk/* /tmp/*
CMD ["sh", "init_command.sh"]
EXPOSE 1194

ENV MODULE_NAME=openvpn \
    DASHBOARD_APP_SERVICE=dashboard \
    DASHBOARD_INTERNAL=dashboard.internal \
    API_INTERNAL=api.internal \
    DB_NAME=openwisp_db \
    TZ=UTC \
    DB_USER=admin \
    DB_PASS=admin \
    DB_HOST=postgres \
    DB_PORT=5432 \
    DB_SSLMODE=disable \
    DB_SSLKEY=None \
    DB_SSLCERT=None \
    DB_SSLROOTCERT=None \
    DB_OPTIONS={} \
    TOPOLOGY_UPDATE_INTERVAL=3

# hadolint ignore=DL3045
COPY ./common/init_command.sh \
    ./common/utils.sh \
    ./openwisp_openvpn/ ./
