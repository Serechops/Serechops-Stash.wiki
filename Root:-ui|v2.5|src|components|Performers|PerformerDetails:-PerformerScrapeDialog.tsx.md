## `PerformerScrapeDialog.tsx`

This file contains a React functional component named `PerformerScrapeDialog`, which is responsible for displaying a dialog for scraping performer data.

### Component Overview:
- This component receives props:
  - `performer`: Partial data of the performer to be scraped.
  - `scraped`: Scraped data of the performer from external sources.
  - `scraper`: Information about the scraper or stash box.
  - `onClose`: Callback function triggered when the dialog is closed, with an optional parameter indicating whether to apply the scraped data.

### Functions Overview:
- `renderScrapedGender`: Renders a dropdown select input for scraped gender data.
- `renderScrapedGenderRow`: Renders a row for scraped gender data in the dialog.
- `renderScrapedTags`: Renders a tag select input for scraped tag data.
- `renderScrapedTagsRow`: Renders a row for scraped tag data in the dialog.
- `renderScrapedCircumcised`: Renders a dropdown select input for scraped circumcised data.
- `renderScrapedCircumcisedRow`: Renders a row for scraped circumcised data in the dialog.
- Other utility functions for translating scraped data, sorting IDs, creating new tags, and creating a new scraped performer item.

### State:
- State variables are used to manage scraped data and new values.
- Each state variable corresponds to a specific scraped field.

### Rendering Functions:
- `renderScrapeRows`: Renders all the rows for scraped data in the dialog.

### Behavior:
- The dialog is displayed only if there is scraped data available.
- Allows the user to edit scraped data and apply the changes.

### Example Usage:
```jsx
<PerformerScrapeDialog performer={partialPerformerData} scraped={scrapedPerformerData} onClose={handleClose} />
```

### Explanation:
In this example, the PerformerScrapeDialog component is rendered with partial performer data and scraped performer data, and the handleClose function is passed as the onClose callback.

This component can be used within a larger application to facilitate scraping performer data from external sources and updating the performer details accordingly.