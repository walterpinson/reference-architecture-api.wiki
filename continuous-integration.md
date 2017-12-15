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

## Jobs
### Build
The build job is responsible for the following:

1. Check out the source code
2. Build the solution
3. Run the unit tests
4. Publish the Infrastructure.WebApi application
5. Store the publish assets and the integration test source code in temporary storage

### Test


### Deploy to Docker Hub


## Workflows