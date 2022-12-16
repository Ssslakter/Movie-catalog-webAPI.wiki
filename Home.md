**В рамках разработки серверной части были применены следующие технологии VCS:**

* Указание описания проделанной работы в коммитах
* Унифицированное наименование веток названиями задач(Task-ов) 
* Использование Feature Branch Workflow

Изначальный репозиторий находится на [GitLab](https://git.hits.tsu.ru/ChauninSlava-Projects/webNET-Hits-backend-aspnet-project-1) _(скорее всего у большинства не будет к нему доступа, поэтому дублирую всё в данный Github репозиторий)_
### Детали
* [Работа с токенами]()
* [Исключения]()
* [Модели данных]()
* [Использование БД]()

## Стек технологий
* Данное WEB API приложение написано на [ASP.NET Core 6.0](https://learn.microsoft.com/ru-ru/aspnet/core/tutorials/first-web-api?view=aspnetcore-6.0&tabs=visual-studio) 
* Для хранения данных используется СУБД [Postgresql 15.0](https://www.postgresql.org/)
* Для интерпретации данных между БД и приложением используется [Entity Framework Core 2.0](https://www.entityframeworktutorial.net/efcore/entity-framework-core.aspx) с подходом Code First
* Приложение использует архитектуру [MVC(Model View Controller)](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
* Авторизация реализована используя механизм [JWT](https://metanit.com/sharp/aspnet5/23.7.php)
* Хранение недействительных токенов реализовано в [Redis](https://redis.io/)
* Для разработки использовалась [Microsoft Visual Studio 2022](https://visualstudio.microsoft.com/ru/vs/)