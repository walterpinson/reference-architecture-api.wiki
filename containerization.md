# Containerization
The Reference Architecture API uses Docker for containerization and to support a build once run in all environments scenario.

The repository includes three (3) Docker configuration files that, collectively, support various build and deploy scenarios.

| File Name | Description
| :--- | :---
| `./.dockerignore` | Instructs Docker to ignore files and folders when building images
| `./Dockerfile` | Instructions to build docker image
| `./docker-compose.yml` | Instructions to build a docker service

## Build the Image
Prior to running a docker container, we must first build a docker image.

This is a simple build.  The Docker file assumes that the application has already been built and published into the `./publish` folder.

```
FROM microsoft/aspnetcore:2.0
WORKDIR /app
COPY ./publish .
ENTRYPOINT ["dotnet", "Infrastructure.WebApi.dll"]
```

The following command builds the image.

```bash
docker build -t walterpinson/reference-architecture-api .
```

## Build and Run the Service