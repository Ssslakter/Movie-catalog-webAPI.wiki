For token operations, the package `Microsoft.AspNetCore.Authentication.JwtBearer` is used.

### 1. First, create a configuration class for convenient modification of global parameters

```cs
public class JwtConfigurations
    {
        public const string Issuer = "MovieDBIssuer"; // издатель токена

        public const string Audience = "MovieDBClient"; // потребитель токена

        private const string Key = "SuperSecretKeyTHISISMYSECRET!!!";   // ключ для шифрования

        public const int Lifetime = 120; // время жизни токена - 120 минут

        public static SymmetricSecurityKey GetSymmetricSecurityKey()
        {
            return new SymmetricSecurityKey(Encoding.ASCII.GetBytes(Key));
        }
    }
```
### 2. When registering or logging in a user, you need to create the token itself

When creating a token, you need to include in it all information about the user, information about the current time, a signature encrypting our key with some algorithm, as well as other global parameters from point 1.

Below is an example of a token creation function

```cs
 public JwtSecurityToken CreateNewToken(ClaimsIdentity identity)
        {
            var now = DateTime.UtcNow;
            var jwt = new JwtSecurityToken(
                issuer: JwtConfigurations.Issuer,
                audience: JwtConfigurations.Audience,
                notBefore: now,
                claims: identity.Claims,
                expires: now.AddMinutes(JwtConfigurations.Lifetime),
                signingCredentials: new SigningCredentials(JwtConfigurations.GetSymmetricSecurityKey(), SecurityAlgorithms.HmacSha256));
            return jwt;
        }

```

In the function argument, a variable `identity` of the class `ClaimsIdentity` is passed. When creating an object of this class, we must pass into it claims about the user, for example, his name or role. More about [ClaimsIdentity](https://learn.microsoft.com/en-us/dotnet/api/system.security.claims.claimsidentity?view=net-6.0).

### 3. Send the token to the user

To send a token, it is enough to wrap the result obtained from the service and serialize it as a server response


```cs
 public async Task<IActionResult> Login([FromBody] LoginCredentials model)
        {
            if (model.Username == null || model.Password == null)
            {
                return BadRequest(new { errorText = "Username or password where null." });
            }
            var identity = await _authService.GetIdentity(model.Username, model.Password);
            if (identity == null)
            {
                return Problem(statusCode: 400, title: "Login failed", detail: " Incorrect username or password");
            }
            var jwt = _authService.CreateNewToken(identity);
            var encodedJwt = new JwtSecurityTokenHandler().WriteToken(jwt);
            return Ok(new Dictionary<string, string>() { { "token", encodedJwt } });
        }
```

### 4. Authentication Check

To handle requests that require authorization, add the `[Authorize]` attribute to the controller method. Now, if a user tries to send a request without a token, the framework will automatically reject it if the headers do not contain a token signed by our server.

### 5. Storage of Invalid Tokens

Each token has its validity period, and after it expires, the server stops accepting it.

However, if a user wants to log out before this period expires, a way to account for invalid tokens is needed so that in case of unscrupulous users, it's not possible to continue sending requests even after logging out of the account.

In this project, the Redis database was used, as it is lightweight and fast for such a task, and it also provides automatic deletion of values after a certain period.

To connect Redis, the package Microsoft.Extensions.Caching.StackExchangeRedis is required. First, add the Redis IP address to appsetting.json; unlike Postgresql, nothing more needs to be specified.
In my case, it's the localhost address `"Redis": "127.0.0.1"`

Then add the database in the Program.cs file


```cs
var redis = builder.Configuration.GetConnectionString("Redis");
builder.Services.AddStackExchangeRedisCache(opts => { opts.Configuration = redis;opts.InstanceName = "JwtCache"; });
```

Create a service that will interact with Redis. The service methods will be called when checking the token for expiry and when logging out of the account.
Only 2 methods are needed: Adding a token and checking a token for presence.
In the constructor, specify parameters indicating how long it will be stored in the database and how long after the absence of requests for it, it will be deleted. It is important that the storage time of the token in the database is not less than the validity period of the token itself, otherwise, it can become valid again even after the user logs out.

Below is an example of the implementation of this service
```cs
public class TokenCacheService: ITokenCacheService
    {
        private readonly IDistributedCache _cache;
        private readonly DistributedCacheEntryOptions _options;

        public TokenCacheService(IDistributedCache cache)
        {
            _options = new DistributedCacheEntryOptions()
                .SetAbsoluteExpiration(DateTime.Now.AddHours(5))
                .SetSlidingExpiration(TimeSpan.FromHours(3));
            _cache = cache;
        }

        public async Task AddToken(string token)
        {
            await _cache.SetAsync(token,Encoding.UTF8.GetBytes("Expired"),_options);
        }

        public async Task<bool> IsTokenInDB(string token)
        {
            var tokenCache = await _cache.GetAsync(token);
            if (tokenCache == null) { return false; }
            return true;
        }
    }
```