## `PerformerScrapeModal.tsx`

This file contains a React functional component named `PerformerScrapeModal`, which represents a modal for scraping performer data from a specific scraper.

### Component Overview:
- This component receives props:
  - `scraper`: Information about the scraper.
  - `name`: Optional performer name for prefilling the input field.
  - `onHide`: Callback function triggered when the modal is closed.
  - `onSelectPerformer`: Callback function triggered when a performer is selected, with the selected performer and the scraper as parameters.

### State:
- State variables are used to manage the input query string (`query`), which is used for searching performers.
- The `loading` state indicates whether data is being fetched.

### Hooks and Ref:
- `useIntl` hook is used for internationalization.
- `useDebounce` hook is used to debounce the input change event to avoid excessive API requests.
- `useRef` hook is used to reference the input element for focusing.

### Rendering:
- The modal displays a header with the name of the scraper.
- It contains an input field for entering performer names, which triggers the debounce function to search performers.
- While loading, a loading indicator is displayed.
- Once data is fetched, a list of performers is displayed as clickable buttons.

### Behavior:
- Allows users to enter a performer name to search for performers from the specified scraper.
- Clicking on a performer button triggers the `onSelectPerformer` callback with the selected performer and scraper.
- The modal can be closed by clicking the cancel button or outside the modal.

### Example Usage:
```jsx
<PerformerScrapeModal
  scraper={scraperInfo}
  name={performerName}
  onHide={handleModalClose}
  onSelectPerformer={handlePerformerSelection}
/>
```

### Explanation:
In this example, the PerformerScrapeModal component is rendered with information about the scraper, a pre-filled performer name, callback functions for modal close and performer selection.