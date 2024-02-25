Below are the primary models used for data storage in the database. Special DTO models are used for data exchange with the client side of the application.


Genre Model:
```cs
 public class Genre
    {
        public Guid Id { get; set; }
        public string? Name { get; set; }
        [JsonIgnore]
        public ICollection<Movie> Movies { get; set; }
    }
```

Review Model:
```cs
public class Review
    {
        public Guid Id { get; set; }
        [Required, JsonIgnore]
        public Movie Movie { get; set; }
        [Required]
        public string ReviewText { get; set; }
        [Range(0, 10)]
        public int Rating { get; set; }
        public bool IsAnonymous { get; set; }
        public DateTime CreateDateTime { get; set; }
        [Required, JsonIgnore]
        public User AuthorData { get; set; }
        [NotMapped]
        public UserShort? Author { get; set; }       
    }
```

Movie Model:
```cs
public class Movie
    {       
        public Guid Id { get; set; }
        public string? Name { get; set; }
        public string? Poster { get; set; }
        public int Year { get; set; }
        public string? Country { get; set; }
        public ICollection<Genre>? Genres { get; set; }
        public int Time { get; set; }
        public string? Tagline { get; set; }
        public string? Description { get; set; }
        public string? Director { get; set; }
        public int? Budget { get; set; }
        public int? Fees { get; set; }
        public int AgeLimit { get; set; }
        public ICollection<Review> Reviews { get; set; }
        public ICollection<User>? favoriteForUsers { get; set; }
    }
```

User Model:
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
        public ICollection<Movie> FavoriteMovies { get; set; }
        public ICollection<Review>? Reviews { get; set; }
        public string Role { get; set; }
    }
```