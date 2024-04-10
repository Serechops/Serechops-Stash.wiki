## `PerformerStashBoxModal.tsx`

This file contains two React functional components: `PerformerSearchResultDetails` and `PerformerStashBoxModal`.

### `PerformerSearchResultDetails` Component:
- This component is responsible for rendering detailed information about a scraped performer.
- It receives a `performer` object as a prop, containing information about the performer.
- Renders performer's image, name, disambiguation, gender, age, country flag, details, and tags.
- `renderImage()`, `calculateAge()`, `renderTags()`, and `renderCountry()` are helper functions to render specific parts of the performer's details.
- Utilizes components like `GenderIcon`, `TruncatedText`, and `CountryFlag` for rendering gender icon, truncated text, and country flag respectively.

### `PerformerSearchResult` Component:
- This component is a wrapper around `PerformerSearchResultDetails` and renders it with some additional styling.
- It receives a `performer` object as a prop.

### `PerformerStashBoxModal` Component:
- This component represents a modal for scraping performer data from a stash box.
- It receives props:
  - `instance`: Information about the stash box.
  - `name`: Optional performer name for prefilling the input field.
  - `onHide`: Callback function triggered when the modal is closed.
  - `onSelectPerformer`: Callback function triggered when a performer is selected.
- State variables are used to manage the input query string (`query`) and loading state (`loading`).
- `useDebounce` hook is used to debounce the input change event.
- Renders a form control for entering performer names and a loading indicator while data is being fetched.
- Displays a list of performers matching the search query, or a message indicating no results found.
- Utilizes `stashboxDisplayName` function to display the stash box name in the modal header.

### Example Usage:
```jsx
<PerformerStashBoxModal
  instance={stashBoxInfo}
  name={performerName}
  onHide={handleModalClose}
  onSelectPerformer={handlePerformerSelection}
/>
```

### Explanation:
In this example, the PerformerStashBoxModal component is rendered with information about the stash box, a pre-filled performer name, and callback functions for modal close and performer selection.