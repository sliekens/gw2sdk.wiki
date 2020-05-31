Follow these steps to implement a service (e.g. /v2/builds) in a consistent way.

## Add a feature folder

Add these folders:

- GW2SDK/Features/{ServiceName}
- GW2SDK/Features/{ServiceName}/Impl
- GW2SDK.Tests/Features/{ServiceName}
- GW2SDK.Tests/Features/{ServiceName}/Fixtures

<details>
<summary>Examples</summary>

### Add a feature folder - example: /v2/account

- GW2SDK/Features/**Accounts**
- GW2SDK/Features/**Accounts**/Impl
- GW2SDK.Tests/Features/**Accounts**
- GW2SDK.Tests/Features/**Accounts**/Fixtures

**DO NOT** include the version.

### Add a feature folder - Example: /v2/account/dungeons

- GW2SDK/Features/**Accounts.Dungeons**
- GW2SDK/Features/**Accounts.Dungeons**/Impl
- GW2SDK.Tests/Features/**Accounts.Dungeons**
- GW2SDK.Tests/Features/**Accounts.Dungeons**/Fixtures

**DO** create the folder directly underneath Features.\
**DO NOT** include the slashes in your folder structure, replace with dots.\
**DO NOT** include the version.
</details>

## Add a service request

Add a class that encapsulates the implementation details for a single API request. The class must inherit `HttpRequestMessage` and initialize the object by calling the base constructor with the HTTP method and URI for the request.

If the request requires query parameters then it's easier to make the constructor private and introduce a Builder object that encapsulates the details of how to build the request.

**DO** draw inspiration from existing code for your implementation.\
**DO** use a class name that describes what the request will do, e.g. `GetBuildRequest`.\
**DO** use `UriKind.Relative`.\
**DO NOT** put the base address in the request URL.

<details>
<summary>Examples</summary>

### Add a service request - example: /v2/build

Simple request without query parameters: the constructor is public.

```csharp
using System;
using System.Net.Http;

namespace GW2SDK.Builds.Impl
{
    public sealed class GetBuildRequest : HttpRequestMessage
    {
        public GetBuildRequest()
            : base(HttpMethod.Get, new Uri("/v2/build", UriKind.Relative))
        {
        }
    }
}
```

### Add a service request - example: /v2/colors?page=n[&page_size=m]

Complex request with mixed required and optional parameters: the constructor is private, a Builder encapsulates the details of the request.

```csharp
using System;
using System.Net.Http;
using GW2SDK.Annotations;

namespace GW2SDK.Colors.Impl
{
    public sealed class GetColorsByPageRequest : HttpRequestMessage
    {
        private GetColorsByPageRequest([NotNull] Uri requestUri)
            : base(HttpMethod.Get, requestUri)
        {
        }

        public sealed class Builder
        {
            private readonly int _page;

            private readonly int? _pageSize;

            public Builder(int page, int? pageSize = null)
            {
                _page = page;
                _pageSize = pageSize;
            }

            public GetColorsByPageRequest GetRequest()
            {
                var resource = $"/v2/colors?page={_page}";
                if (_pageSize.HasValue)
                {
                    resource += $"&page_size={_pageSize.Value}";
                }

                return new GetColorsByPageRequest(new Uri(resource, UriKind.Relative));
            }
        }
    }
}
```

</details>

## Add an empty DTO

Create an empty class to act as a placeholder for the data from the service.

<details>
<summary>Examples</summary>

### Add an empty DTO - example: /v2/build

```csharp
using GW2SDK.Annotations;

namespace GW2SDK.Builds
{
    [PublicAPI]
    [DataTransferObject]
    public sealed class Build
    {
    }
}
```

**DO** use `PublicAPIAttribute` and `DataTransferObjectAttribute`.\
**DO NOT** worry about it being empty, we will add members later using a [Test-driven][TDD] approach.
</details>

## Add a DTO test class with fixture

Create a fixture class with `IAsyncLifetime` that gets JSON from the API and stores it in a property.

Create a test class with `IClassFixture<YourFixture>` that serializes the JSON to your DTO and makes assertions about the result. Use these assertions to implement your DTO from the previous step.

At the minimum you should have one test that throws an exception if the JSON contains properties that can't be serialized. Run this test **often** to get good feedback about missing members, invalid casts and so on. You will have a fully implemented DTO once this test turns green. Create an issue with the code and **full** test output if you get stuck.

Once your DTO is complete you should add some additional tests to verify your assumptions. For each property on the DTO, ask yourself some questions:

- Can this property be missing, null or empty?
- (If it is an array) should it have a min/max length?
- (If it is a string) should it have a min/max length? Can this be an enum?
- (If it is a number) can it contain decimals? Should it have a min/max range?

This list is incomplete because it really depends on the feature. Use the [Wiki][Wiki] and your common sense. Sometimes you have to assume things that are undocumented. Write tests to verify your assumptions. The main goal is to make sure that you're using types and nullability correctly.

<details>
<summary>Examples</summary>

### Add a DTO test class with fixture - example: /v2/build

Fixture:

```csharp
using System.Net.Http;
using System.Threading.Tasks;
using GW2SDK.Builds.Impl;
using GW2SDK.Tests.TestInfrastructure;
using Xunit;

namespace GW2SDK.Tests.Features.Builds.Fixtures
{
    public class BuildFixture : IAsyncLifetime
    {
        public string Build { get; private set; }

        public async Task InitializeAsync()
        {
            var http = new Container().Resolve<IHttpClientFactory>().CreateClient("GW2SDK");

            using (var request = new GetBuildRequest())
            using (var response = await http.SendAsync(request).ConfigureAwait(false))
            {
                response.EnsureSuccessStatusCode();
                Build = await response.Content.ReadAsStringAsync().ConfigureAwait(false);
            }
        }

        public Task DisposeAsync() => Task.CompletedTask;
    }
}
```

DTO test:

```csharp
using GW2SDK.Builds;
using GW2SDK.Impl.JsonConverters;
using GW2SDK.Tests.Features.Builds.Fixtures;
using GW2SDK.Tests.TestInfrastructure;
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
        [Trait("Feature",    "Builds")]
        [Trait("Category",   "Integration")]
        [Trait("Importance", "Critical")]
        public void Class_ShouldHaveNoMissingMembers()
        {
            var settings = new JsonSerializerSettingsBuilder().UseTraceWriter(new XunitTraceWriter(_output))
                                                              .UseMissingMemberHandling(MissingMemberHandling.Error)
                                                              .Build();

            // Next statement throws if there are missing members
            _ = JsonConvert.DeserializeObject<Build>(_fixture.Build, settings);
        }

        [Fact]
        [Trait("Feature",  "Builds")]
        [Trait("Category", "Integration")]
        public void Id_ShouldBePositive()
        {
            var settings = new JsonSerializerSettingsBuilder().UseTraceWriter(new XunitTraceWriter(_output)).Build();

            var actual = JsonConvert.DeserializeObject<Build>(_fixture.Build, settings);

            Assert.InRange(actual.Id, 1, int.MaxValue);
        }
    }
}
```

**DO** use a Trait with key "Feature" and a value that matches your folder structure.\
**DO** use a Trait with key "Category" and a value of "Integration".\
**DO** use the [ITestOutputHelper][TestOutputHelper] to make debugging tests easier.

</details>

## Add a service

Create a service class that executes requests and returns DTOs to the caller.

<details>
<summary>Examples</summary>

### Add a service - example: /v2/build

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using GW2SDK.Annotations;
using GW2SDK.Builds.Impl;
using GW2SDK.Impl.JsonConverters;
using Newtonsoft.Json;

namespace GW2SDK.Builds
{
    [PublicAPI]
    public sealed class BuildService
    {
        private readonly HttpClient _http;

        public BuildService([NotNull] HttpClient http)
        {
            _http = http ?? throw new ArgumentNullException(nameof(http));
        }

        public async Task<Build> GetBuild([CanBeNull] JsonSerializerSettings settings = null)
        {
            using (var request = new GetBuildRequest())
            using (var response = await _http.SendAsync(request).ConfigureAwait(false))
            {
                response.EnsureSuccessStatusCode();
                var json = await response.Content.ReadAsStringAsync().ConfigureAwait(false);
                return JsonConvert.DeserializeObject<Build>(json, settings ?? Json.DefaultJsonSerializerSettings);
            }
        }
    }
}
```

**DO** use `PublicAPIAttribute`.\
**DO** assume HttpClient is configured with an Authorization header (if needed).\
**DO** assume HttpClient is configured with a Schema Version header.\
**DO NOT** add or remove headers from [DefaultRequestHeaders][DefaultRequestHeaders].\
**DO NOT** add an interface. This is already the highest level of abstraction so an interface would not add (much) value here.\
**DO NOT** install additional dependencies without creating a detailed issue to explain why.

</details>

## Add a service test class

Create a Test class that initializes the Service and tests assumptions about what the service should do.

<details>
<summary>Examples</summary>

### Add a Service Test Class - Example: /v2/build

```csharp
using System.Threading.Tasks;
using GW2SDK.Builds;
using GW2SDK.Tests.TestInfrastructure;
using Xunit;

namespace GW2SDK.Tests.Features.Builds
{
    public class BuildServiceTest
    {
        [Fact]
        [Trait("Feature",  "Builds")]
        [Trait("Category", "Integration")]
        public async Task GetBuild_ShouldReturnBuild()
        {
            var services = new Container();
            var sut = services.Resolve<BuildService>();

            var actual = await sut.GetBuild();

            Assert.IsType<Build>(actual);
        }
    }
}
```

**DO** use a Trait with key "Feature" and a value that matches your folder structure.\
**DO** use a Trait with key "Category" and a value of "Integration".\

</details>

## Final remarks

We've taken a hard dependency on Newtonsoft.Json. This may seem unfortunate, but it is necessary... at least until something better comes along.\
Until then, feel free to use every feature that Json.NET has to offer. When the time comes to replace Json.NET with something better, we'll simply ship a new major version.

<!-- References -->
[DefaultRequestHeaders]: https://docs.microsoft.com/en-us/dotnet/api/system.net.http.httpclient.defaultrequestheaders?view=netstandard-2.0 "HttpClient.DefaultRequestHeaders Property"
[TDD]: https://en.wikipedia.org/wiki/Test-driven_development "Test-driven Development"
[TestOutputHelper]: https://xunit.net/docs/capturing-output "Capturing Output with ITestOutputHelper"
[Wiki]: https://wiki.guildwars2.com/wiki/API:Main "Guild Wars 2 API Wiki"
