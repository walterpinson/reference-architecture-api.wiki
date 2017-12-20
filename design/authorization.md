# Microservice Authorization
## Overview
Authorization takes place at two different levels in the API Reference Architecture.  The first authorization checks take place in the REST API implmentation of the Infrastructure.WebApi layer. The second authorization checks take place in the application server implementation in the Infrastructure.Server layer.

## API Authorization

### Authentication

#### Startup.cs
Configure the JWT bearer authentication middleware inside Startup.cs.  First, tell the JWT bearer authentication middleware which JWT claim will contain the user identifier that should be mapped to the HttpContext User Identity. 

```c#
// Add Authentication Support
var tokenValidationParameters = new TokenValidationParameters
{
    NameClaimType = "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier"
};
```

Configure the authentication middleware so that it uses the JwtBearer defaults.  But configure the JwtBearer middleware with the details from the authorization service that will be supplying the bearer tokens.  This will enable to middleware to validate the tokens and peroform the necessary mappings.

```c#
string domain = $"https://{Configuration["NoteTaking:UserProfileService:Auth0:Domain"]}/";
services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;

}).AddJwtBearer(options =>
{
    options.Authority = domain;
    options.Audience = Configuration["NoteTaking:UserProfileService:Auth0:ApiIdentifier"];
    options.TokenValidationParameters = tokenValidationParameters;
});
```

#### Program.cs
Wire up the authentication middleware via the app builder.
```c#
app.UseAuthentication();
```

### Authorization
#### HasScopeRequirements.cs
HasScopeRequirement.cs is an AuthorizationHandler and we wire it via policy requirements in Program.cs  The constructor for HasScopeRequirements is below.  But the real work happens in the `HandleRequirementAsync` method.

```c#
    public HasScopeRequirement(string scope, string issuer)
    {
        this.scope = scope;
        this.issuer = issuer;
    }
```

#### Program.cs
This is how scopes are made known to the .NET authorization middleware.  Once configured here, the policy identifiers can be used to limit access to controller actions via the Authorization attribute.

```c#
services.AddAuthorization(options =>
{
    options.AddPolicy("https://company.dev/notetaking/pingsecure", 
        policy => policy
                    .Requirements
                    .Add(new HasScopeRequirement("https://company.dev/notetaking/pingsecure", domain)));
    options.AddPolicy("https://company.dev/notetaking/default", 
        policy => policy
                    .Requirements
                    .Add(new HasScopeRequirement("https://company.dev/notetaking/default", domain)));
    options.AddPolicy("https://company.dev/notetaking/categories:read", 
        policy => policy
                    .Requirements
                    .Add(new HasScopeRequirement("https://company.dev/notetaking/categories:read", domain)));
    options.AddPolicy("https://company.dev/notetaking/categories:write", 
        policy => policy
                    .Requirements
                    .Add(new HasScopeRequirement("https://company.dev/notetaking/categories:write", domain)));
});
```

## Application Server Authorization