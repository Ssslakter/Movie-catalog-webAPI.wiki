## Exceptions
In this project, catching and handling exceptions for user requests are implemented, which can lead to errors during the processing of requests related to the database.

Below are the exceptions and the cases of their use

### 1. NotFoundException
A custom exception, used when accessing an object that does not exist in the database.

For example, in the code below, the exception is thrown if the user was not found by their name.

```cs
private async Task<User> FindUserByUserName(string name)
        {
            var user = await _dbContext.Users.FirstOrDefaultAsync(x => x.UserName == name);
            if (user == null)
            {
                _logger.LogInformation("User was not found in DB");
                throw new NotFoundException($"User with ID {name} doesn't exist!");
            }
            return user;
        }
```

### 2. ArgumentException
Used when data operations are not feasible, for example, adding a review that already exists.
### 3. PermissionDeniedException
A custom exception, used when requests try to change or access data of other users, to which the user does not have access.

### These exceptions are caught in the controllers, which then send responses to the client

* `Ok()` is returned when everything is executed without exceptions.
* `BadRequest()` is returned for exceptions 2 and 3.
* `NotFound()` is returned for exception 1.
* `Problem(statusCode: 500, title: "Something went wrong on the server")` is returned for any other server error.