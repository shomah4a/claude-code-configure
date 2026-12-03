FROM ubuntu:26.04

# 旧ベースイメージ (amazoncorretto:21-al2023) が設定していた ENV を引き継ぐ。
# JAVA_HOME のパスはアーキテクチャ名を含む。Node.js の取得も linux-x64 固定のため amd64 前提とする。
ENV LANG=C.UTF-8
ENV JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64

# apt の対話プロンプト (tzdata 等) を抑止する。ビルド時のみ有効にするため ARG にする
ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get -y upgrade
RUN apt-get -y install wget gpg

# for corretto
RUN wget https://apt.corretto.aws/corretto.key -O /tmp/corretto.key
RUN cat /tmp/corretto.key | gpg --dearmor -o /usr/share/keyrings/corretto-keyring.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/corretto-keyring.gpg] https://apt.corretto.aws stable main" | tee /etc/apt/sources.list.d/corretto.list

RUN apt-get update

# システムパッケージの更新と必要なツールのインストール
# `which` は仮想パッケージのため実体の gnu-which を指定する
RUN apt-get install -y --no-install-recommends \
    java-21-amazon-corretto-jdk \
    java-25-amazon-corretto-jdk \
    git \
    python3 \
    python3-pip \
    python3-venv \
    build-essential \
    tar \
    xz-utils \
    jq \
    procps \
    poppler-utils \
    curl \
    ca-certificates \
    wget \
    gnu-which \
    emacs-nox \
    rcs \
    graphviz \
    && rm -rf /var/lib/apt/lists/*

# mise のインストール
# インストールスクリプト (curl | sh) は使わず、リリースのバイナリを取得して SHA256 を照合する。
# バージョンを上げるときは、同じリリースの SHASUMS256.txt にある mise-v<version>-linux-x64 の値で MISE_SHA256 も更新する。
# MISE_ 接頭辞の変数をコンテナの実行時環境に残さないため ARG にする
ARG MISE_VERSION=2026.12.2
ARG MISE_SHA256=dac16fb5eb713f043378f016d1c0b62119e19023e6a469e56504f0f10cb1bab5
RUN curl -fsSL -o /tmp/mise https://github.com/jdx/mise/releases/download/v${MISE_VERSION}/mise-v${MISE_VERSION}-linux-x64 && \
    echo "${MISE_SHA256}  /tmp/mise" | sha256sum -c - && \
    install -m 755 /tmp/mise /usr/local/bin/mise && \
    rm /tmp/mise

# Node.js 22のインストール
ENV NODE_VERSION=22.17.1
RUN curl -fsSL https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.xz \
    | tar -xJ -C /usr/local --strip-components=1

# Claude Codeをグローバルインストール
RUN npm install -g @anthropic-ai/claude-code@2.1.332

# Codex をグローバルインストール
RUN npm install -g @openai/codex@0.163.0

# 作業ディレクトリを設定
WORKDIR /app

# Claude Code LSP Plugin
# RUN claude plugins add jdtls-lsp@claude-plugins-official

# ubuntuユーザーの作成
# ホスト側ユーザーとファイル所有者を揃えるため uid/gid は 1000 に固定する。
# Ubuntu 24.04 以降のベースイメージには uid 1000 の ubuntu ユーザーが既に存在するため、
# 存在する場合は uid/gid とシェルを明示的に揃え、存在しない場合のみ作成する。
# 最後にビルド時アサーションを行い、期待と異なればビルドを失敗させる。
ENV CONTAINER_UID=1000
ENV CONTAINER_GID=1000
RUN set -eu; \
    if id ubuntu >/dev/null 2>&1; then \
        groupmod -g ${CONTAINER_GID} ubuntu; \
        usermod -u ${CONTAINER_UID} -g ${CONTAINER_GID} -s /bin/bash ubuntu; \
    else \
        groupadd -g ${CONTAINER_GID} ubuntu; \
        useradd -m -u ${CONTAINER_UID} -g ${CONTAINER_GID} -s /bin/bash ubuntu; \
    fi; \
    test "$(id -u ubuntu)" = "${CONTAINER_UID}"; \
    test "$(id -g ubuntu)" = "${CONTAINER_GID}"; \
    test "$(getent passwd ubuntu | cut -d: -f7)" = "/bin/bash"; \
    install -d -o ubuntu -g ubuntu \
        /home/ubuntu \
        /home/ubuntu/.ivy2 \
        /home/ubuntu/.config \
        /home/ubuntu/bin

# ヘルスチェック
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD claude --version && java -version

USER ubuntu

RUN cat <<'EOF' > /home/ubuntu/.bashrc
PATH=$PATH:$HOME/bin
alias myclaude="claude --permission-mode auto"
alias mycodex="codex -s danger-full-access -a on-request"
EOF


# デフォルトコマンド
CMD ["claude"]
