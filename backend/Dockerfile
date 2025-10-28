# Use Ubuntu 22.04 as base image
FROM ubuntu:22.04

# Set environment variables
ENV DEBIAN_FRONTEND=noninteractive

# Install system dependencies including software-properties-common
RUN apt-get update && \
    apt-get install -y maven openjdk-21-jdk git tzdata dos2unix && \
    rm -rf /var/lib/apt/lists/*

# Create a non-root user with password
RUN useradd -u 10002 -ms /bin/bash ajays && \
    echo 'ajays:ajays' | chpasswd && \
    adduser ajays sudo

COPY --chown=ajays:ajays start.sh /home/ajays/start.sh

RUN chmod +x /home/ajays/start.sh

COPY --chown=ajays:ajays pom.xml.json /home/ajays/pom.xml.json

# Switch to non-root user
USER 10002


RUN cd /home/ajays && mvn clean install -DskipTests && rm pom.xml.json

# Expose the port will use
EXPOSE 3001

WORKDIR /home/ajays

ENTRYPOINT ["/home/ajays/start.sh"]