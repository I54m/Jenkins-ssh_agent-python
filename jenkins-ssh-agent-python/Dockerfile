# Base from official SSH agent with JDK 25 on Debian
FROM jenkins/ssh-agent:latest-debian-jdk25

# Switch to root to install packages
USER root

# Install Python 3, venv, pip, and basic tools
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        python3 \
        python3-venv \
        python3-pip \
        python3-setuptools \
        python3-wheel \
        python3-build \
        build-essential \
        git \
        curl \
        ca-certificates \
    && rm -rf /var/lib/apt/lists/*
