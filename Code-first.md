To use EntityFrameworkCore in a project, it is necessary to install the `Microsoft.EntityFrameworkCore` packages using the NuGet package manager.

The Code First approach includes several stages.

### 1. Creating Data Models
To create models, simply create data classes specifying properties of various types. An example of a user model is given below.

* To implement a many-to-many relationship, we place a collection of entities in both model classes we want to link. In the example, `User` has a collection of `Movie` (and `Movie` has a collection of `User` too).
* For a one-to-many relationship, a property that has the class of the entity whose key will then be the foreign key in the database is specified.
* For a one-to-one relationship, it is sufficient to simply add properties with each other's classes.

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

As you can see, attributes can be specified for properties. This is a convenient way to add various data integrity constraints, for example, **Required** requires that the property be mandatory. You can read more about attributes (Data Annotations) [here](https://learn.microsoft.com/en-us/ef/core/modeling/entity-properties?tabs=data-annotations%2Cwithout-nrt).

### 2. Creating Context and Connecting DBMS
To create a context, we inherit from the DbContext class, specify the sets of entities in properties, and pass options to the constructor.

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

The options contain information about the DBMS to be used, so when adding the context to the program, it is necessary to specify the connection string, which is usually stored in the **appsettings.json** file.

```json
"ConnectionStrings": {
    "Default": "Server=localhost;Database=MovieDB;UserID=postgres;Password=postgres;"
  }
```

Below is an example of such a string for PostgreSQL and code for connecting the context. It is worth noting that the method in the options will differ depending on the NuGet package installed, which is needed to connect to the database.

```cs
var connection = builder.Configuration.GetConnectionString("default");
builder.Services.AddDbContext<moviedbcontext>(opts => opts.UseNpgsql(connection));
```

### 3. Creating Migration
After creating the models and connecting the database, it is necessary to add the models to the DBMS. This is done using migration.

Simply call the **`Add-Migration <Migration Name>`** command in the package manager console.

To apply the migration, execute the command **`Update-Database`**.