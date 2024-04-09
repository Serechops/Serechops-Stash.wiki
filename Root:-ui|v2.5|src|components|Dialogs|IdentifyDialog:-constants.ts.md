## `constants.ts`

This file defines various constants and utility functions related to scene fields and scraper sources in the application.

## Scene Fields Constants:

### `sceneFields`:
- This constant array contains the list of fields associated with a scene entity.
- Fields include "title", "code", "date", "director", "details", "url", "studio", "performers", "tags", and "stash_ids".
- The `as const` assertion is used to ensure that the array elements are of a specific literal type.

### `SceneField`:
- This type alias represents the individual scene fields from the `sceneFields` array.
- It is defined as the union of all elements in the `sceneFields` array.

### `multiValueSceneFields`:
- This constant array contains scene fields that can have multiple values, such as "studio", "performers", and "tags".

### `sceneFieldMessageID()`:
- This function maps a scene field to its corresponding internationalization message ID.
- It returns the message ID for the provided scene field, handling special cases like "code" and "studio".

## Scraper Source Interface:

### `IScraperSource`:
- This interface defines the structure of a scraper source object.
- It includes properties like `id`, `displayName`, `stash_box_endpoint`, `scraper_id`, and `options`.
- The `stash_box_endpoint` and `scraper_id` properties are optional, while the `options` property is of type `IdentifyMetadataOptionsInput` from the generated GraphQL schema.

### Explanation:

These constants and utility functions help maintain consistency and provide convenient access to scene fields and scraper sources throughout the application.
