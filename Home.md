## Общее
Проект представляет собой Backend для клиент-серверного приложения - каталога фильмов, frontend часть можно найти в другом репозитории. Проект выполнялся в рамках основ Web разработке в HITS

Посмотреть общую информацию о проекте [можно на данной странице](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Info#о-проекте)
## VCS
**В рамках разработки серверной части были применены следующие технологии VCS:**

* Указание описания проделанной работы в коммитах
* Унифицированное наименование веток названиями задач(Task-ов) 
* Использование Feature Branch Workflow

Изначальный репозиторий находится на [GitLab](https://git.hits.tsu.ru/ChauninSlava-Projects/webNET-Hits-backend-aspnet-project-1) _(скорее всего у большинства не будет к нему доступа, поэтому дублирую всё в данный Github репозиторий)_
## Детали
* [Работа с токенами](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Работа-с-токенами)
* [Исключения](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Исключения)
* [Модели данных](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Модели-данных)
* Использование БД
  * [Про Code first](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Code-first)
  * [ER схема предметной области](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/ER-схема)
  * [Диаграмма классов данная в спецификации](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/Диаграмма-классов)

## Немного о CI/CD
Данный бэкенд также использовался для лабораторной работы по CI/CD.
1. Приложение сначала проходит стадию сборки
2. Затем проходит некоторые базовые тесты, такие как, например, проверка на подключение к БД и корректная работа сервисов
3. Далее идет окончательная сборка для деплой
4. Собственно сам деплой на сервер, в моем случае деплой происходил на локальную машину с одним открытым портом

Также стоит упомянуть, что первые 3 этапа происходят в [Docker](https://docs.docker.com/) контейнерах

 Подробнее о нем можно почитать на [этой странице](https://github.com/Ssslakter/Movie-catalog-webAPI/wiki/CI-CD)

## Стек технологий
* Данное WEB API приложение написано на [ASP.NET Core 6.0](https://learn.microsoft.com/ru-ru/aspnet/core/tutorials/first-web-api?view=aspnetcore-6.0&tabs=visual-studio) 
* Для хранения данных используется СУБД [Postgresql 15.0](https://www.postgresql.org/)
* Для интерпретации данных между БД и приложением используется [Entity Framework Core 2.0](https://www.entityframeworktutorial.net/efcore/entity-framework-core.aspx) с подходом Code First
* Приложение использует архитектуру [MVC(Model View Controller)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
* Авторизация реализована используя механизм [JWT](https://metanit.com/sharp/aspnet5/23.7.php)
* Хранение недействительных токенов реализовано в [Redis](https://redis.io/)
* Для разработки использовалась [Microsoft Visual Studio 2022](https://visualstudio.microsoft.com/ru/vs/)