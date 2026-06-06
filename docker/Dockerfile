FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
ENV PATH=$JAVA_HOME/bin:$PATH

# Install base packages
RUN apt-get update && apt-get install -y \
    openjdk-21-jdk \
    git \
    build-essential \
    gcc \
    g++ \
    make \
    cmake \
    qemu-system-arm \
    qemu-utils \
    wget \
    curl \
    python3 \
    python3-pip \
    vim \
    nano \
    tree \
    unzip \
    zip \
    gnupg \
    lsb-release \
    net-tools \
    iputils-ping \
    sudo \
    && rm -rf /var/lib/apt/lists/*

# Add Jenkins repository key
RUN mkdir -p /usr/share/keyrings && \
    curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | \
    gpg --dearmor -o /usr/share/keyrings/jenkins-keyring.gpg

# Add Jenkins repository
RUN echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.gpg] https://pkg.jenkins.io/debian-stable binary/" \
    > /etc/apt/sources.list.d/jenkins.list

# Install Jenkins
RUN apt-get update && \
    apt-get install -y jenkins && \
    rm -rf /var/lib/apt/lists/*

# Verify installations during build
RUN java -version
RUN git --version
RUN python3 --version
RUN qemu-system-arm --version
RUN jenkins --version

WORKDIR /workspace

# Jenkins Web UI
EXPOSE 8080

# Jenkins Agent Port
EXPOSE 50000

CMD ["/bin/bash"]
