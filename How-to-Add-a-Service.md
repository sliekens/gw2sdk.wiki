Follow these steps to implement a service (e.g. /v2/builds) in a consistent way.

## Add a Feature Folder

Add these folders:

- GW2SDK/Features/{ServiceName}
- GW2SDK/Infrastructure/{ServiceName}
- GW2SDK.Tests/Features/{ServiceName}
- GW2SDK.Tests/Features/{ServiceName}/Fixtures

<details>
<summary>Examples</summary>

### Example: /v2/account

- GW2SDK/Features/**Accounts**
- GW2SDK/Infrastructure/**Accounts**
- GW2SDK.Tests/Features/**Accounts**
- GW2SDK.Tests/Features/**Accounts**/Fixtures

**DO NOT** include the version.

### Example: /v2/account/dungeons

- GW2SDK/Features/**Accounts.Dungeons**
- GW2SDK/Infrastructure/**Accounts.Dungeons**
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
using System.Net.Http;
using System.Threading.Tasks;

namespace GW2SDK.Features.Builds
{
    public interface IBuildJsonService
    {
        Task<HttpResponseMessage> GetBuild();
    }
}
```

Default implementation:

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using GW2SDK.Features.Builds;

namespace GW2SDK.Infrastructure.Builds
{
    public sealed class BuildJsonService : IBuildJsonService
    {
        private readonly HttpClient _http;

        public BuildJsonService([NotNull] HttpClient http)
        {
            _http = http ?? throw new ArgumentNullException(nameof(http));
        }

        public async Task<HttpResponseMessage> GetBuild()
        {
            var resource = new UriBuilder(_http.BaseAddress)
            {
                Path = "/v2/build"
            };

            return await _http.GetAsync(resource.Uri, HttpCompletionOption.ResponseHeadersRead).ConfigureAwait(false);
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
using GW2SDK.Infrastructure;

namespace GW2SDK.Features.Builds
{
    [DataTransferObject]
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

At the minimum you should have one test that throws an exception if the JSON contains properties that can't be serialized. Run this test **often** to get good feedback about missing members, invalid casts and so on. You will have a fully implemented DTO once this test turns green. Create an issue with the **full** test output if you get stuck.

Once your DTO is complete you should add some additional tests to verify your assumptions:

For each property, ask yourself some questions:

- Can this property be missing, null or empty?
- (If it is an array) should it have a min/max length?
- (If it is a string) can this be an enum? Should it have a min/max length?
- (If it is a number) can it contain decimals? Should it have a min/max range?

This list is incomplete because it really depends on the feature. Use the [Wiki][Wiki] and your common sense. Sometimes you have to assume things that are undocumented. Write tests to verify your assumptions. The main goal is to make sure that you're using types and nullability correctly.

<details>
<summary>Examples</summary>

### Example: /v2/build

Test Fixture:

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using GW2SDK.Extensions;
using GW2SDK.Infrastructure.Builds;
using GW2SDK.Tests.Shared.Fixtures;
using Microsoft.Extensions.Http;
using Polly;
using Xunit;

namespace GW2SDK.Tests.Features.Builds.Fixtures
{
    public class BuildFixture : IAsyncLifetime
    {
        private readonly ConfigurationFixture _configuration = new ConfigurationFixture();

        private readonly HttpClient _http;

        public BuildFixture()
        {
            var policy = Policy.TimeoutAsync<HttpResponseMessage>(TimeSpan.FromSeconds(3));
            var handler = new PolicyHttpMessageHandler(policy)
            {
                InnerHandler = new SocketsHttpHandler()
            };
            _http = new HttpClient(handler, true)
            {
                BaseAddress = _configuration.BaseAddress
            };
        }

        public string JsonBuildObject { get; set; }

        public async Task InitializeAsync()
        {
            _http.UseLatestSchemaVersion();

            var service = new BuildJsonService(_http);

            var response = await service.GetBuild();
            response.EnsureSuccessStatusCode();
            JsonBuildObject = await response.Content.ReadAsStringAsync();
        }

        public Task DisposeAsync()
        {
            _http.Dispose();
            return Task.CompletedTask;
        }
    }
}
```

Test Class:

```csharp
using GW2SDK.Extensions;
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

        private Build CreateSut(JsonSerializerSettings jsonSerializerSettings)
        {
            _output.WriteLine(_fixture.JsonBuildObject);
            var sut = new Build();
            JsonConvert.PopulateObject(_fixture.JsonBuildObject, sut, jsonSerializerSettings);
            return sut;
        }

        [Fact]
        [Trait("Feature", "Builds")]
        [Trait("Category", "Integration")]
        [Trait("Importance", "Critical")]
        public void Build_ShouldHaveNoMissingMembers()
        {
            _ = CreateSut(Json.DefaultJsonSerializerSettings.WithMissingMemberHandling(MissingMemberHandling.Error));
        }

        [Fact]
        [Trait("Feature", "Builds")]
        [Trait("Category", "Integration")]
        public void Build_Id_ShouldBePositive()
        {
            var sut = CreateSut(Json.DefaultJsonSerializerSettings);

            Assert.InRange(sut.Id, 1, int.MaxValue);
        }
    }
}
```

**DO** use a Trait with key "Feature" and a value that matches your folder structure.\
**DO** use a Trait with key "Category" and a value of "Integration".\
**DO** use the [ITestOutputHelper][TestOutputHelper] to make debugging tests easier.

</details>

## Add a Serialization Service

The last step ties everything together. Add a service that gets JSON from the API service, serializes it to DTOs and returns them to the caller.

<details>
<summary>Examples</summary>

### Example: /v2/build

```csharp
using System;
using System.Threading.Tasks;
using GW2SDK.Infrastructure;
using Newtonsoft.Json;

namespace GW2SDK.Features.Builds
{
    public sealed class BuildService
    {
        private readonly IBuildJsonService _api;

        public BuildService([NotNull] IBuildJsonService api)
        {
            _api = api ?? throw new ArgumentNullException(nameof(api));
        }

        public async Task<Build> GetBuild([CanBeNull] JsonSerializerSettings settings = null)
        {
            var response = await _api.GetBuild().ConfigureAwait(false);
            response.EnsureSuccessStatusCode();
            var json = await response.Content.ReadAsStringAsync().ConfigureAwait(false);
            return JsonConvert.DeserializeObject<Build>(json, settings ?? Json.DefaultJsonSerializerSettings);
        }
    }
}
```

**DO NOT** add an interface. This is already the highest level of abstraction so an interface would not add (much) value here.\
**DO NOT** install additional dependencies without creating a detailed issue to explain why.

</details>

## Final Remarks

We've taken a hard dependency on Newtonsoft.Json. This may seem unfortunate, but it is necessary... at least until something better comes along.\
Until then, feel free to use every feature that Json.NET has to offer. When the time comes to replace Json.NET with something better, we'll simply ship a new major version.


<!-- References -->
[HttpClient]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient?view=netstandard-2.0 "HttpClient Class"
[DefaultRequestHeaders]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultrequestheaders?view=netstandard-2.0 "HttpClient.DefaultRequestHeaders Property"
[WebClient]: https://docs.microsoft.com/en-us/dotnet/api/system.net.webclient?view=netstandard-2.0 "WebClient Class"
[TDD]: https://en.wikipedia.org/wiki/Test-driven_development "Test-driven Development"
[TestOutputHelper]: https://xunit.net/docs/capturing-output "Capturing Output with ITestOutputHelper"
[Wiki]: https://wiki.guildwars2.com/wiki/API:Main "Guild Wars 2 API Wiki"