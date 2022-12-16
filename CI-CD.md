## Как работает пайплайн?
**Всего есть 4 стадии (Stages):**
1. Сборка
2. Тесты
3. Отгрузка финальной сборки в регистр контейнеров
4. Деплой

Примерно так выглядит весь пайплайн в GitLab. Здесь также есть этапы для поднятия GitLab Pages на Ruby. Они происходят независимо от результата основного пайплайна
![image](https://user-images.githubusercontent.com/67190162/208038424-21ec393c-5951-4a64-802e-c7e6f9084c2a.png)

### Используемые переменные
Для более гибкой конфигурации пайплайна использовались глобальные переменные, а также некоторые переменные для конкретных типов работ:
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
### Сборка
На этапе сборки запускается диагностика кода с помощью линтера и проверяется билд, поэтому для образа используется dotnet sdk.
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

### Тесты
На этапе тестов проверяется подключение к базе данных.

Строка подключения берется из переменной проекта. (Так как доступ к БД есть только в локальной сети этот этап может пройти только один раннер на хосте, именно на нем стоят теги для тестирования)

В качестве артефактов остаются логи тестирования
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

### Финальная сборка и отгрузка в регистр контейнеров
Сборка практически ничем не отличается от 1 этапа, кроме наличия `publish`.

В следующем примере кода происходит авторизация по токену джобы и отправка в регистр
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
### Деплой
Указываем стандартные параметры для работы приложения, подтягиваем образ из регистра контейнеров и запускаем приложение. В данном случае Runner в качестве среды использует не Docker, а обычный shell  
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