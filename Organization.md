# Organization

## Overview
One of the best ways to understand this reference architecture is to get familiar with the way that the source and supporting files are organized.

## Folders
![Top Level](images/repository.organization.png)
### Top Level Folders

| Folder Name | Description
| :--- | :---
| `./.circleci` | Contains CircleCI build configuration files
| `./postman` | Contains Postman collection and environment configuration files
| `./publish` | Contains distribution files necessary to publish the .Net Core WebApi application
| `./sh` | Contains bash shell scripts needed to configure environment and build the .Net Core solution
| `./src` | Contains application source code
| `./test` | Contains unit tests and integration tests

### Top Level Files

| File Name | Description
| :--- | :---
| `./.dockerignore` | Instructs Docker to ignore files and folders when building images
| `./Dockerfile` | Instructions to build docker image
| `./docker-compose.yml` | Instructions to build a docker service
| `./.gitignore` | Instructs Git which files and folders are not to be copied into the repository
| `./NuGet.config` | Configure valid NuGet package sources
| `./reference-architecture-api.sln` | .Net Core solution file
| `./README.md` | Instructions to setup, build, and run the Reference Architecture API

## Projects

## Namespaces

## Container Configuration

## Build Scripts

## .Net Solution