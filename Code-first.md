# Code first
Для использования EntityFrameworkCore в проекте необходимо установить пакеты Microsoft.EntityFrameworkCore используя менеджер пакетов NuGet

Подход Code First включает в себя несколько этапов

### 1. Создание моделей данных
Для создания моделей просто создаем классы данных указывая свойства различных типов. В примере ниже указан пример модели для пользователя.

* Для реализации связи многие ко многим мы размещаем коллекцию сущностей в обоих классах моделей которые мы хотим связать. В примере у `User` есть коллекция `Movie` (у `Movie` также есть коллекция `User`)
* Для связи 1 ко многим указывается свойство имеющее класс той сущности, ключ которой потом будет внешним ключем в базе данных
* Для связи 1 к 1 достаточно просто добавить свойства с классами друг друга
```cs
public class User
    {

        public Guid Id { get; set; }
        [Required]
        public string UserName { get; set; }
        [Required]
        public string Name { get; set; }

        [Required, EmailAddress]
        public string Email { get; set; }
        [Required]
        public string PasswordHash { get; set; }
        [DataType(DataType.Date)]
        public DateTime BirthDate { get; set; }
        public Gender? Gender { get; set; }
        public string? AvatarLink { get; set; }
        public ICollection<movie> FavoriteMovies { get; set; }
        public ICollection<review>? Reviews { get; set; }
        public string Role { get; set; }
    }
```

Как можно заметить у свойств можно указать атрибуты. Это удобный способ добавить различные ограничения целостности на данные, например **Requiered** требует чтобы свойство было обязательным. Подробнее про атрибуты(Data Annotations) можно почитать [здесь](https://learn.microsoft.com/en-us/ef/core/modeling/entity-properties?tabs=data-annotations%2Cwithout-nrt)

### 2. Создание контекста и подключение СУБД
Для создания контекста наследуемся от класса DbContext, в свойствах указываем множества сущностей и передаем опции в конструктор.
```cs
public class MovieDBContext : DbContext
    {
        public DbSet<movie> Movies { get; set; }
        public DbSet<user> Users { get; set; }
        public DbSet<review> Reviews { get; set; }
        public DbSet<genre> Genres { get; set; }

        public MovieDBContext(DbContextOptions<moviedbcontext> options) : base(options)
        {
            Database.EnsureCreated();
        }
    }
```

В опциях содержится информация о СУБД, которая будет использоваться, поэтому при добавлении контекста в программу нужно указать строку подключения, которую обычно хранят в файле **appsettings.json**
```json
"ConnectionStrings": {
    "Default": "Server=localhost;Database=MovieDB;UserID=postgres;Password=postgres;"
  }
```

Ниже пример такой строки для Postgresql и код для подключени контекста. Стоит заметить, что для конкртеной СУБД метод в опциях будет отличаться в зависимости от установленного NuGet пакета, который нужен для подключения к базе данных 
```cs
var connection = builder.Configuration.GetConnectionString("default");
builder.Services.AddDbContext<moviedbcontext>(opts => opts.UseNpgsql(connection));
```

### 3. Создание миграции
После создания моделей и подключения базы данных необходимо добавить модели в СУБД. Это делается с помощью миграции.

Достаточно вызвать в консоле менеджера пакетов команду **`Add-Migration <Название миграции>`**

Для применения миграции нужно выполнить команду **`Update-Database`**