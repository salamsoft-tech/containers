FROM ubuntu:noble-20250805

SHELL ["/bin/bash", "-xo", "pipefail", "-c"]

RUN apt-get update && \
    apt-get install -y locales \
    && rm -rf /var/lib/apt/lists/* \
	&& localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
ENV LANG en_US.UTF-8

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
        git \
        j2cli \
        nano \
        unzip \
    && rm -rf /var/lib/apt/lists/*

# Install PostgreSQL client
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        postgresql-common \
    && /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y \
    && apt-get install -y --no-install-recommends \
        postgresql-client-17 \
    && rm -rf /var/lib/apt/lists/*

# Install Node
ENV NODE_VERSION 22
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.2/install.sh | bash

ARG TARGETARCH

RUN apt-get update && \
    apt-get install -y  --no-install-recommends \
        python3-pip \
        python3-lxml-html-clean && \
    if [ -z "${TARGETARCH}" ]; then \
        TARGETARCH="$(dpkg --print-architecture)"; \
    fi; \
    WKHTMLTOPDF_ARCH=${TARGETARCH} \
    && curl -o wkhtmltox.deb -sSL https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_${WKHTMLTOPDF_ARCH}.deb \
    && apt-get install -y --no-install-recommends ./wkhtmltox.deb \
    && rm -rf /var/lib/apt/lists/* wkhtmltox.deb

ENV ODOO_VERSION 18.0
ARG ODOO_RELEASE=20260731
RUN curl -o odoo.deb -sSL http://nightly.odoo.com/${ODOO_VERSION}/nightly/deb/odoo_${ODOO_VERSION}.${ODOO_RELEASE}_all.deb \
    && apt-get update \
    && apt-get -y install --no-install-recommends ./odoo.deb \
    && rm -rf /var/lib/apt/lists/* odoo.deb

RUN pip3 install --upgrade --break-system-packages \
    click-odoo-contrib \
    docxtpl \
    jwt \
    openpyxl \
    openupgradelib \
    phonenumbers \
    reportlab \
    python-barcode

# Opens password-protected bank statements (KTB) for bac_bank_statement_import.
# Pinned to what the sample env runs. Its own layer, so the unpinned list above
# keeps its cache; cryptography comes from Ubuntu (41.x, satisfies >=39) and is
# left as it is.
RUN pip3 install --break-system-packages \
    msoffcrypto-tool==6.1.0 \
    olefile==0.47

RUN mkdir -p /opt/oca-addons && cd /opt/oca-addons && \
    OCA_REPOS=( \
        account-financial-tools \
    	currency \
        hr \
        partner-contact \
        payroll \
        reporting-engine \
        server-auth \
        server-backend \
        server-tools \
        server-ux \
        web \
        stock-logistics-barcode \
        spreadsheet \
    ) && \
    for REPO in "${OCA_REPOS[@]}"; do \
        repo_dir=`mktemp -d` && \
        git clone --depth 1 --branch ${ODOO_VERSION} https://github.com/OCA/${REPO}.git ${repo_dir} && \
        mv `find ${repo_dir} -type f -name '__manifest__.py' -exec dirname {} \;` . && \
        rm -r ${repo_dir} ; \
    done

RUN mkdir /opt/apps-addons
COPY addons /opt/apps-addons

ENTRYPOINT ["/opt/scripts/entrypoint.sh"]
CMD ["/opt/scripts/run.sh"]

COPY scripts/ /opt/scripts/

EXPOSE 8069 8072
VOLUME ["/var/lib/odoo", "/mnt/extra-addons"]
