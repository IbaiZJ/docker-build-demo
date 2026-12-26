# syntax=docker/dockerfile:1

############ Stage 1: build ############
FROM maven:3-eclipse-temurin-21 AS build
WORKDIR /build

# Dependency definition only: this layer changes rarely.
# The cache mount keeps the downloaded libraries outside the image layers.
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -ntp dependency:go-offline

# Source code: this layer changes often
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -ntp package -DskipTests

############ Test stage: only runs with --target test ############
FROM build AS test
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -ntp test

############ Stage 2: runtime ############
FROM eclipse-temurin:21-jre AS final
ARG APP_VERSION=0.0.0
LABEL org.opencontainers.image.version=${APP_VERSION} \
      org.opencontainers.image.source="https://github.com/IbaiZJ/docker-build-demo" \
      org.opencontainers.image.description="Demo Spring Boot application" \
      org.opencontainers.image.licenses="MIT"
WORKDIR /app

RUN groupadd --system app && useradd --system --gid app --no-create-home app

COPY --from=build /build/target/*.jar app.jar

USER app
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
