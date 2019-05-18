We use Traits to categorize tests. At the moment they are only for documentation but soon we'll use them for automation too.

## Feature Trait

If your test is associated with something inside a Feature folder, use this trait with the name of that folder.

- `[Trait("Feature", "Accounts")]`
- `[Trait("Feature", "Builds")]`
- `[Trait("Feature", "Items")]`

## Category Trait

At the moment we only have two major categories.

- `[Trait("Category", "Unit")]`
- `[Trait("Category", "Integration")]`

## Importance Trait

Soon we'll have daily integration tests with support for notifications. If a critical test fails, it will trigger an alert.

- `[Trait("Importance", "Critical")]`
