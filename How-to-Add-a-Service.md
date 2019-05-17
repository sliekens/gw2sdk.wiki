Follow these steps to implement a service (e.g. /v2/builds) in a consistent way.

1. Add an empty feature folder
2. Add an empty JSON service
3. Add an empty Data Transfer Object (DTO)
4. Add an empty DTO service


Add a test fixture to hold JSON data
Add a DTO test
Add a service test


## Add a Feature folder

Add these folders:

- GW2SDK/Features/{ServiceName}
- GW2SDK/Features/{ServiceName}/Infrastructure
- GW2SDK.Tests/Features/{ServiceName}
- GW2SDK.Tests/Features/{ServiceName}/Fixtures

### Example: /v2/account

- GW2SDK/Features/**Accounts**
- GW2SDK/Features/**Accounts**/Infrastructure
- GW2SDK.Tests/Features/**Accounts**
- GW2SDK.Tests/Features/**Accounts**/Fixtures

**DO NOT** include the version.

### Example: /v2/account/dungeons

- GW2SDK/Features/**Accounts.Dungeons**
- GW2SDK/Features/**Accounts.Dungeons**/Infrastructure
- GW2SDK.Tests/Features/**Accounts.Dungeons**
- GW2SDK.Tests/Features/**Accounts.Dungeons**/Fixtures

**DO** create the folder directly underneath Features and replace the slashes with dots.\
**DO NOT** include the slashes in your folder structure.\
**DO NOT** include the version.

## Add a JSON Service

Add an interface that matches the API.

**DO** provide a default implementation.\
**DO** draw inspiration from other services for your implementation.

### Example: /v2/build

Interface:

```csharp
using System.Threading.Tasks;

namespace GW2SDK.Features.Builds.Infrastructure
{
    public interface IJsonBuildService
    {
        Task<string> GetBuild();
    }
}
```

Default implementation:

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using GW2SDK.Infrastructure;

namespace GW2SDK.Features.Builds.Infrastructure
{
    public sealed class JsonBuildService : IJsonBuildService
    {
        private readonly HttpClient _http;

        public JsonBuildService([NotNull] HttpClient http)
        {
            _http = http ?? throw new ArgumentNullException(nameof(http));
        }

        public async Task<string> GetBuild()
        {
            return await _http.GetStringAsync("/v2/build");
        }
    }
}
```

**DO** use [System.Net.Http.HttpClient][HttpClient].\
**DO** assume HttpClient is configured with a BaseAddress.\
**DO** assume HttpClient is configured with an Authorization header (if needed).\
**DO** assume HttpClient is configured with a Schema Version header.\
**DO NOT** add or remove headers from [DefaultRequestHeaders][DefaultRequestHeaders].\
**DO NOT** use [System.Net.WebClient][WebClient].\
**DO NOT** install additional dependencies without creating a detailed issue to explain why.

## Add an Empty Data Transfer Object

## Add a DTO Service

## 


[HttpClient]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netstandard-2.0 "HttpClient Class"
[DefaultRequestHeaders]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultrequestheaders?view=netstandard-2.0 "HttpClient.DefaultRequestHeaders Property"
[WebClient]: https://docs.microsoft.com/en-us/dotnet/api/system.net.webclient?view=netstandard-2.0 "WebClient Class"