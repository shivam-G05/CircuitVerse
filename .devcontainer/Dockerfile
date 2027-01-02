# Pragmatic: small slim base, single apt layer, Node via copy (no nodesource GPG dance).
FROM ruby:4.0.10-slim

RUN apt-get update -qq \
  && apt-get install --no-install-recommends -y \
    build-essential git pkg-config cmake \
    libpq-dev postgresql-client \
    libvips imagemagick shared-mime-info \
    libyaml-dev zlib1g-dev libzstd-dev \
    libcairo2-dev libpango1.0-dev libjpeg-dev libgif-dev librsvg2-dev \
    yosys \
  && apt-get clean \
  && rm -rf /var/lib/apt/lists/*

COPY --from=node:22-bookworm-slim /usr/local/bin/node /usr/local/bin/node
COPY --from=node:22-bookworm-slim /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -sf /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
  && ln -sf /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
  && npm install -g yarn \
  && gem install bundler -v 4.0.10 --no-document \
  && node --version && yarn --version && bundler --version

# System libraries for the headless browser that spec/system uses.
RUN npx -y playwright@1.55.1 install-deps chromium \
  && rm -rf /var/lib/apt/lists/*

# Non-root user; on Linux, Dev Containers changes its UID/GID to match the host user,
# so the gem and Yarn folders must be writable for any UID.
RUN useradd --create-home --uid 1000 --shell /bin/bash dev \
  && mkdir -p /usr/local/share/yarn-cache \
  && chown -R dev:dev /usr/local/bundle /usr/local/share/yarn-cache \
  && find /usr/local/bundle /usr/local/share/yarn-cache -type d -exec chmod 1777 {} +
