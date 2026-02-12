FROM python:3.12-slim-bookworm

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8
ENV TZ=Asia/Shanghai

WORKDIR /workspace

# ---------------- System ----------------
RUN apt-get update && apt-get install -y --no-install-recommends \
    \
    # Build
    build-essential \
    cmake \
    ninja-build \
    pkg-config \
    \
    # Media
    ffmpeg \
    libsndfile1 \
    sox \
    libsox-fmt-all \
    libgl1 \
    libglib2.0-0 \
    \
    # Dev tools
    vim \
    git \
    tmux \
    tree \
    jq \
    ripgrep \
    fd-find \
    bat \
    fzf \
    \
    # Network / Debug
    curl \
    wget \
    iputils-ping \
    net-tools \
    lsof \
    strace \
    htop \
    openssh-client \
    \
    # Base
    ca-certificates \
    tzdata \
    locales \
    \
    && rm -rf /var/lib/apt/lists/*

# ---------------- Locale ----------------
RUN sed -i 's/# en_US.UTF-8 UTF-8/en_US.UTF-8 UTF-8/' /etc/locale.gen \
    && locale-gen
