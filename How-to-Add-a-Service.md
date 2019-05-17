Follow these steps to implement a service (e.g. /v2/builds) in a consistent way.

## Add a Feature folder

Add these folders:

- GW2SDK/Features/{ServiceName}
- GW2SDK/Features/{ServiceName}/Infrastructure
- GW2SDK.Tests/Features/{ServiceName}
- GW2SDK.Tests/Features/{ServiceName}/Fixtures

<details>
<summary>Examples</summary>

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

**DO** create the folder directly underneath Features.\
**DO NOT** include the slashes in your folder structure, replace with dots.\
**DO NOT** include the version.
</details>

## Add a JSON Service

Add an interface that matches the API.

**DO** provide a default implementation.\
**DO** draw inspiration from other services for your implementation.

<details>
<summary>Examples</summary>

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
</details>

## Add an Empty Data Transfer Object

Create an empty class to act as a placeholder for the data from the service.

<details>
<summary>Examples</summary>

### Example: /v2/build

```csharp
namespace GW2SDK.Features.Builds
{
    public sealed class Build
    {
    }
}
```

**DO NOT** worry about it being empty, we will add members later using a [Test-driven][TDD] approach.
</details>

## Add a Test Fixture and Test Class

Head on over to the Tests project and create a class that gets data from the JSON service and stores it in a property.\
Use the test fixture to implement and test your DTO from the previous step.


<details>
<summary>Examples</summary>

### Example: /v2/build

Test Fixture:

```csharp
using System.Net.Http;
using System.Threading.Tasks;
using GW2SDK.Extensions;
using GW2SDK.Features.Builds.Infrastructure;
using GW2SDK.Tests.Shared.Fixtures;
using Xunit;

namespace GW2SDK.Tests.Features.Builds.Fixtures
{
    public class BuildFixture : IAsyncLifetime
    {
        public string Json { get; set; }

        public async Task InitializeAsync()
        {
            var configuration = new ConfigurationFixture();

            var http = new HttpClient()
                .WithBaseAddress(configuration.BaseAddress)
                .WithLatestSchemaVersion();

            var service = new JsonBuildService(http);

            Json = await service.GetBuild();
        }

        public Task DisposeAsync() => Task.CompletedTask;
    }
}
```

Test Class:

```csharp
using GW2SDK.Features.Builds;
using GW2SDK.Infrastructure;
using GW2SDK.Tests.Features.Builds.Fixtures;
using Newtonsoft.Json;
using Xunit;
using Xunit.Abstractions;

namespace GW2SDK.Tests.Features.Builds
{
    public class BuildTest : IClassFixture<BuildFixture>
    {
        public BuildTest(BuildFixture fixture, ITestOutputHelper output)
        {
            _fixture = fixture;
            _output = output;
        }

        private readonly BuildFixture _fixture;

        private readonly ITestOutputHelper _output;

        [Fact]
        [Trait("Feature", "Builds")]
        [Trait("Category", "Integration")]
        public void Build_ShouldHaveNoMissingMembers()
        {
            _output.WriteLine(_fixture.Json);

            var sut = new Build();

            var serializerSettings = Json.DefaultJsonSerializerSettings;
            serializerSettings.MissingMemberHandling = MissingMemberHandling.Error;

            JsonConvert.PopulateObject(_fixture.Json, sut, serializerSettings);
        }
    }
}
```

**DO** use a Trait with key "Feature" and a value that matches your folder structure.\
**DO** use a Trait with key "Category" and a value of "Integration".\
**DO** use the [ITestOutputHelper][TestOutputHelper] to make debugging tests easier.
</details>

<!-- References -->
[HttpClient]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netstandard-2.0 "HttpClient Class"
[DefaultRequestHeaders]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultrequestheaders?view=netstandard-2.0 "HttpClient.DefaultRequestHeaders Property"
[WebClient]: https://docs.microsoft.com/en-us/dotnet/api/system.net.webclient?view=netstandard-2.0 "WebClient Class"
[TDD]: https://en.wikipedia.org/wiki/Test-driven_development "Test-driven Development"
[TestOutputHelper]: https://xunit.net/docs/capturing-output "Capturing Output with ITestOutputHelper"