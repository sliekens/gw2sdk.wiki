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

**DO NOT** include the version

- GW2SDK/Features/**Accounts**
- GW2SDK/Features/**Accounts**/Infrastructure
- GW2SDK.Tests/Features/**Accounts**
- GW2SDK.Tests/Features/**Accounts**/Fixtures

### Example: /v2/account/dungeons

**DO** create the folder directly underneath Features and replace the slashes with dots\
**DO NOT** include the slashes in your folder structure\
**DO NOT** include the version

- GW2SDK/Features/**Accounts.Dungeons**
- GW2SDK/Features/**Accounts.Dungeons**/Infrastructure
- GW2SDK.Tests/Features/**Accounts.Dungeons**
- GW2SDK.Tests/Features/**Accounts.Dungeons**/Fixtures


## Add a JSON Service

## Add an Empty Data Transfer Object

## Add a DTO Service

## 
