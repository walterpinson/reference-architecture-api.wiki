# Microservice Authorization
## Overview
Authorization takes place at two different levels in the API Reference Architecture.  The first authorization checks take place in the REST API implmentation of the Infrastructure.WebApi layer. The second authorization checks take place in the application server implementation in the Infrastructure.Server layer.

## API Authorization

```c#
            // Add Authentication Support
            var tokenValidationParameters = new TokenValidationParameters
            {
                NameClaimType = "http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier"
            };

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

            services.AddAuthorization(options =>
            {
                options.AddPolicy("https://company.dev/notetaking/pingsecure", 
                    policy => policy.Requirements.Add(new HasScopeRequirement("https://company.dev/notetaking/pingsecure", domain)));
                options.AddPolicy("https://company.dev/notetaking/default", 
                    policy => policy.Requirements.Add(new HasScopeRequirement("https://company.dev/notetaking/default", domain)));
                options.AddPolicy("https://company.dev/notetaking/categories:read", 
                    policy => policy.Requirements.Add(new HasScopeRequirement("https://company.dev/notetaking/categories:read", domain)));
                options.AddPolicy("https://company.dev/notetaking/categories:write", 
                    policy => policy.Requirements.Add(new HasScopeRequirement("https://company.dev/notetaking/categories:write", domain)));
            });
```

```c#
            app.UseAuthentication();
```

## Application Server Authorization