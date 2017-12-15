# Continuous Integration

The reference architecture uses CircleCI as its continuous integration service.  The CircleCI configuration files are located in the repository at `./circleci/config.yml`.

## CircleCI Workflow

The CircleCI workflow feature allows us to create several jobs and chain them together in different configurations.  There are three jobs defined in this CircleCI configuration file.

1. build
2. test_integration
3. deploy_to_dockerhub

These jobs are chained together in four different workflows.

1. buid_only
1. build_test
1. build_test_deploy
1. build_deploy

## Build

## Test

## Deploy to Docker Hub