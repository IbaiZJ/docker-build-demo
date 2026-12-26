# syntax=docker/dockerfile:1

# Declared before the first FROM: can only be used in FROM lines
ARG DOTNET_VERSION=10.0

############ Stage 1: build ############
FROM mcr.microsoft.com/dotnet/sdk:${DOTNET_VERSION} AS build
ARG APP_VERSION=0.0.0
WORKDIR /src

# Dependency definition only: this layer changes rarely
COPY Directory.Build.props ./
COPY src/DemoApi/DemoApi.csproj src/DemoApi/
RUN dotnet restore src/DemoApi/DemoApi.csproj

# Source code: this layer changes often
COPY src/DemoApi/ src/DemoApi/
RUN dotnet publish src/DemoApi/DemoApi.csproj \
        -c Release -o /app/publish --no-restore -p:Version=${APP_VERSION}

############ Test stage: only runs with --target test ############
FROM build AS test
COPY tests/DemoApi.Tests/ tests/DemoApi.Tests/
RUN dotnet test tests/DemoApi.Tests/DemoApi.Tests.csproj -c Release

############ Stage 2: runtime ############
FROM mcr.microsoft.com/dotnet/aspnet:${DOTNET_VERSION} AS final
ARG APP_VERSION=0.0.0
LABEL org.opencontainers.image.version=${APP_VERSION} \
      org.opencontainers.image.source="https://github.com/IbaiZJ/docker-build-demo" \
      org.opencontainers.image.description="Demo API" \
      org.opencontainers.image.licenses="MIT"
WORKDIR /app

COPY --from=build /app/publish .

EXPOSE 8080
USER $APP_UID
ENTRYPOINT ["dotnet", "DemoApi.dll"]
