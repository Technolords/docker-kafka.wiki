# Docker image for Kafka

#### Index
- [Introduction](https://github.com/Technolords/docker-kafka/wiki#introduction)
- [Build phase](https://github.com/Technolords/docker-kafka/wiki#build-phase)
- [Run phase](https://github.com/Technolords/docker-kafka/wiki#run-phase)

## Introduction

This page explains how the *Dockerfile* works as well how the files are orchestrated that are used
within the image (i.e. by Kafka)

## Build phase

The Dockerfile uses the multi stage feature (multiple `from` statements).

![build-phase](https://github.com/Technolords/docker-kafka/blob/master/github/images/docker-build.png)

The image being created comes with two additional artifacts:
- Health check
- Docker run

### Health check

This health check is based on native JMX information, rather than
sending messages to some kind of test topic to keep it pure. For more
details, see:
- https://github.com/Technolords/tool-kafka-healthcheck

### Docker run

As the image expect a mount point for it's configuration it relies and
expects configuration files there. To ensure the container is bootstrapped
with the correct default values, and subsequently with given environment
variables, the *DockerRun* utility takes care of this.

## Run phase

![run-phase](https://github.com/Technolords/docker-kafka/blob/master/github/images/docker-run.png)

The first time it will copy property files in the *config* folder so
Kafka can run. In doing so, the *server.properties* will be generated
with sensible defaults.

Subsequent times the container is started it skip the initialization phase
but it will merge environment variables in the *server.properties* file.
Not that this step is also done in the first time together with the initialization.

For environment variables to be picked up, they must be prefixed with `KAFKA.`