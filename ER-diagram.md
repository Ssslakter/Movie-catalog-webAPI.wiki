### Image of the ER diagram for the domain:

![ER](https://user-images.githubusercontent.com/67190162/208034902-ccf8eb2a-9073-4105-a31f-1feb1667a5ea.png)

### Below are the attributes of entity sets and relationship sets

* User(Name, BirthDate, UserName, Email, PasswordHash, Role, AvatarLink, Gender)

* Movie(Name, Poster, Year, Country, Time, Tagline, Description, Director, Budget, Fees, AgeLimit)

* Review(Rating, ReviewText, IsAnonymous, CreateDateTime)

* Genre(Name)

* User-review(USER, REVIEW)(1:M)

* Favorite-movies(USER, MOVIE)(M:N)

* Film-reviews(FILM, REVIEW)(1:M)

* Movie-genres(MOVIE, GENRE)(N:M)
