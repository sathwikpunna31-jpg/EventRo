
FROM jenkins/jenkins:lts

USER root

# Install Docker CLI, Node.js, npm and download utilities
RUN apt-get update \
    && apt-get install -y docker.io nodejs npm curl \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install Docker Compose CLI plugin
RUN mkdir -p /usr/local/lib/docker/cli-plugins \
    && curl -SL https://github.com/docker/compose/releases/download/v2.32.4/docker-compose-linux-x86_64 \
       -o /usr/local/lib/docker/cli-plugins/docker-compose \
    && chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# Allow Jenkins to access Docker Desktop socket
RUN usermod -aG 0 jenkins

USER jenkins
