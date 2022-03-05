Before you can run the tests, there are a few things you need to do.

- Set up API keys
- Make your keys available to the test suite

Head on over to the [API Key Management](https://account.arena.net/applications) page and create two keys.

- Name: GW2SDK-Basic, permissions: 'account' only
- Name: GW2SDK-Full, permissions: all available permissions

NB: the key names must match exactly.

### User secrets

Next add your keys to the test suite with the user-secrets tool.

Open a terminal inside the Git root directory and type:

```sh
dotnet user-secrets --project GW2SDK.Tests set ApiKeyBasic XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXXXXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX
dotnet user-secrets --project GW2SDK.Tests set ApiKeyFull YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYYYYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY
```
