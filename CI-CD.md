## How does the pipeline work?
**There are 4 stages in total:**
1. Build
2. Tests
3. Shipping the final build to the container registry
4. Deploy

This is roughly what the entire pipeline looks like in GitLab. There are also stages for setting up GitLab Pages on Ruby. They occur regardless of the result of the main pipeline.
![image](https://user-images.githubusercontent.com/67190162/208038424-21ec393c-5951-4a64-802e-c7e6f9084c2a.png)

### Used Variables
For more flexible pipeline configuration, global variables were used, as well as some variables for specific types of jobs:
```yml
variables:
  VERSION: '0.1'
  CONFIG: 'Release'
  CONTAINER_NAME: 'movie-catalog-api'

.dotnet-test-vars:
  variables:
    TESTS_PATH: './MovieCatalogAPI.Tests/MovieCatalogAPI.Tests.csproj'
    LOG_PATH: 'app/Tests/logs'

.dotnet-build-vars:
  variables:
    PROJECT_PATH: './MovieCatalogAPI/MovieCatalogAPI.csproj'  
    RELEASE_BUILD_PATH: 'published'
    TARGET_OS: "linux"
```
### Build
At the build stage, code diagnostics are run using a linter, and the build is checked, so a dotnet sdk image is used.
```yaml
build_job:
  tags:
    - build
  extends:
    - .dotnet-build-vars
  image: mcr.microsoft.com/dotnet/sdk:6.0-jammy-amd64
  stage: build
  script:
    - dotnet format --diagnostics $PROJECT_PATH
    - dotnet build $PROJECT_PATH -o $RELEASE_BUILD_PATH -c $CONFIG --os $TARGET_OS --version-suffix $VERSION
```

### Tests
At the test stage, the database connection is checked.

The connection string is taken from the project variable. (Since access to the DB is only available on the local network, this stage can only be passed by one runner on the host, it has the tags for testing)

Test logs remain as artifacts.
```yml
test_job:
  tags:
    - test
  needs: 
    - build_job
  extends:
    - .dotnet-test-vars
  environment: test
  image: mcr.microsoft.com/dotnet/sdk:6.0-jammy-amd64
  stage: test
  variables:
    ConnectionStrings__Default: $DATABASE_CONNECTION_STRING
  only:
    - branches
  script:
    - dotnet test $TESTS_PATH --logger "trx;logfilename=testResults.trx"
    - mkdir -p $LOG_PATH
    - mv MovieCatalogAPI.Tests/TestResults/testResults.trx $LOG_PATH
  services:
    - name: redis:alpine
  artifacts:
    paths:
      - $LOG_PATH  # saving logs
```

### Final Build and Shipping to the Container Registry
The build is almost no different from the first stage, except for the presence of `publish`.

In the following code example, authorization is done using the job token and sent to the registry.
```yml
load_to_registry_job:
  extends:
    - .dotnet-build-vars
  tags:
    - build
  image: docker
  stage: build_prod
  needs: ["build_prod_job"]
  only:
    - master
  script:
    - docker login -u $CI_REGISTRY_USER -p  $CI_JOB_TOKEN $CI_REGISTRY
    - echo $RELEASE_BUILD_PATH 
    - docker build --build-arg BUILD_PATH=$RELEASE_BUILD_PATH -t $CI_REGISTRY/$CI_REGISTRY_IMAGE . 
    - docker push $CI_REGISTRY/$CI_REGISTRY_IMAGE
  dependencies:
    - build_prod_job
```
### Deploy
We specify standard parameters for the application to work, pull the image from the container registry, and launch the application. In this case, the Runner uses a regular shell as an environment instead of Docker.  
```yml
deploy_job:
  environment: production
  variables:
    ASPNETCORE_URLS: http://0.0.0.0:7268
  stage: deploy
  only:
    - master
  script:
    - docker login -u $CI_REGISTRY_USER -p  $CI_JOB_TOKEN $CI_REGISTRY
    - docker images
    - docker pull $CI_REGISTRY/$CI_REGISTRY_IMAGE
    - docker run -d --name $CONTAINER_NAME --rm -p 7268:7268 -e ASPNETCORE_URLS=$ASPNETCORE_URLS -e ConnectionStrings__Default=$DATABASE_CONNECTION_STRING $CI_REGISTRY/$CI_REGISTRY_IMAGE
  services:
    - redis:alpine
```