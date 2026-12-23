# Cross-language LTO needs the Rust and Emscripten LLVM versions to be compatible
# See https://doc.rust-lang.org/rustc/linker-plugin-lto.html

# LLVM version: 18~21
FROM emscripten/emsdk:5.0.5

ENV CARGO_HOME=/.cargo \
    PATH="/.cargo/bin:$PATH" \
    RUSTUP_HOME=/.rustup

RUN embuilder --lto=thin build libc libc++ libc++abi libc++-noexcept libc++abi-noexcept \
    libcompiler_rt libdlmalloc libsockets libstubs zlib

# LLVM version: 17
# The installer is pinned to a version and checked against its published SHA-256
ARG RUSTUP_VERSION=1.29.4
RUN case "$(uname -m)" in \
        x86_64) RUSTUP_SHA256=dd881cd289f588cae10e098b675fe77e2dc66cba7246a2ef2381f33a0f363c13 ;; \
        aarch64) RUSTUP_SHA256=62688ed6e38d7331725d3d7d6029811188350be85d74f07f6edf22929a8a9125 ;; \
        *) echo "No rustup checksum for $(uname -m)" >&2; exit 1 ;; \
    esac && \
    curl -sSf -o /tmp/rustup-init "https://static.rust-lang.org/rustup/archive/$RUSTUP_VERSION/$(uname -m)-unknown-linux-gnu/rustup-init" && \
    echo "$RUSTUP_SHA256  /tmp/rustup-init" | sha256sum -c - && \
    chmod +x /tmp/rustup-init && \
    /tmp/rustup-init --default-toolchain 1.94.0 --target wasm32-unknown-emscripten -y && \
    rm /tmp/rustup-init && \
    chmod -R 777 /.cargo /.rustup /emsdk