FROM alpine:3.16 AS builder
WORKDIR /opt

# Install build deps and rustup non-interactively; set CARGO_HOME to a stable location
RUN apk add --no-cache clang lld curl build-base linux-headers git ca-certificates \
    && curl -sSf https://sh.rustup.rs -o rustup.sh \
    && chmod +x rustup.sh \
    && RUSTUP_HOME=/usr/local/rustup CARGO_HOME=/usr/local/cargo ./rustup.sh -y --no-modify-path \
    && rm -f rustup.sh \
    && ln -s /usr/local/cargo/bin/cargo /usr/local/bin/cargo || true

ENV PATH=/usr/local/cargo/bin:${PATH}

# Clone pinned commit and build release artifacts
RUN git clone https://github.com/foundry-rs/foundry.git /opt/foundry \
    && cd /opt/foundry \
    && git reset --hard b554ab1fec09087fa3a35c6728968edca6debcf2 \
    && cargo build --release --locked \
    && strip /opt/foundry/target/release/forge /opt/foundry/target/release/cast /opt/foundry/target/release/anvil

FROM alpine:3.16 AS runtime
LABEL maintainer="maintainer@example.com"

ENV GLIBC_KEY=https://alpine-pkgs.sgerrand.com/sgerrand.rsa.pub \
    GLIBC_KEY_FILE=/etc/apk/keys/sgerrand.rsa.pub \
    GLIBC_RELEASE=https://github.com/sgerrand/alpine-pkg-glibc/releases/download/2.35-r0/glibc-2.35-r0.apk \
    ANVIL_FORK_URL=https://rpc.ankr.com/eth_goerli \
    PATH=/usr/local/bin:${PATH}

# Install runtime deps and glibc (gcompat for compatibility)
RUN apk add --no-cache gcompat wget ca-certificates \
    && wget -q -O ${GLIBC_KEY_FILE} ${GLIBC_KEY} \
    && wget -q -O /tmp/glibc.apk ${GLIBC_RELEASE} \
    && apk add --allow-untrusted /tmp/glibc.apk \
    && rm -f /tmp/glibc.apk

# Copy built binaries from builder stage
COPY --from=builder /opt/foundry/target/release/forge /usr/local/bin/forge
COPY --from=builder /opt/foundry/target/release/cast /usr/local/bin/cast
COPY --from=builder /opt/foundry/target/release/anvil /usr/local/bin/anvil

# Create non-root user and fix permissions
RUN adduser -D -u 1000 foundry \
    && chown -R foundry:foundry /usr/local/bin/forge /usr/local/bin/cast /usr/local/bin/anvil \
    && chmod +x /usr/local/bin/forge /usr/local/bin/cast /usr/local/bin/anvil

EXPOSE 8545

# Default entry: run anvil with the fork URL env var (expandable at runtime)
ENTRYPOINT ["sh", "-c", "/usr/local/bin/anvil --fork-url \"$ANVIL_FORK_URL\" --hostname 0.0.0.0"]
