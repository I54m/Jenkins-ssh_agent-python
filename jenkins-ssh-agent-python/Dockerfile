# Base from official SSH agent with JDK 25 on Debian
FROM jenkins/ssh-agent:latest-debian-jdk25

# Switch to root to install packages
USER root

# Install Python 3, venv, pip, and basic tools
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
		wget \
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

# Download and overwrite the stripped-down JLink runtime with a full JDK 25
RUN wget -qO- https://api.adoptium.net/v3/binary/latest/25/ga/linux/x64/jdk/hotspot/normal/eclipse?project=jdk | \
    tar -xzf - --strip-components=1 -C /opt/java/openjdk