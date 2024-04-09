## `FrontPageConfig.tsx`

This file contains components related to configuring the front page content.

## AddContentModal Component:

### Props:
- `onClose`: Function to be called when the modal is closed.
- `existingSavedFilterIDs`: Array of existing saved filter IDs.
- `candidates`: GraphQL query result containing the candidate filters.

### State:
- `contentType`: String representing the type of content being added.
- `premadeFilterIndex`: Index of the selected premade filter.
- `savedFilter`: ID of the selected saved filter.

### Functions:
- `onTypeSelected(t: string)`: Function to handle the selection of content type.
- `isValid()`: Function to check if the selected content is valid.
- `doAdd()`: Function to add the selected content.

### Rendering Logic:
- Renders a modal to add content to the front page.
- Allows selection between premade filters and saved filters.
- Renders form controls based on the selected content type.
- Renders buttons to cancel or add content.

## ContentRow Component:

### Props:
- `content`: Front page content to be displayed.
- `allSavedFilters`: Array of all saved filters.
- `onDelete`: Function to delete the content.

### Functions:
- `title()`: Function to generate the title for the content row.

### Rendering Logic:
- Renders a row for each front page content item.
- Displays the title of the content and a delete button.

## FrontPageConfig Component:

### Props:
- `onClose`: Function to be called when the configuration is closed.

### Hooks:
- `useContext`: Hook to access context data.
- `useEffect`: Hook to perform side effects.
- `useState`: Hook to manage component state.

### Functions:
- `onDragStart(event: React.DragEvent<HTMLElement>, index: number)`: Function to handle drag start event.
- `onDragOver(event: React.DragEvent<HTMLElement>, index?: number)`: Function to handle drag over event.
- `onDragOverDefault(event: React.DragEvent<HTMLDivElement>)`: Function to handle drag over event for default behavior.
- `onDrop()`: Function to handle drop event.
- `addSavedFilter(content?: FrontPageContent)`: Function to add a saved filter.
- `deleteSavedFilter(index: number)`: Function to delete a saved filter.

### Rendering Logic:
- Renders a modal to add content.
- Allows drag and drop reordering of existing content.
- Renders buttons to add, cancel, or save changes.

### useEffect:
- Retrieves all saved filters when the component mounts.
- Updates the current content based on the retrieved filters and the UI configuration.

### Rendering Logic:
- Renders a modal to add content.
- Allows drag and drop reordering of existing content.
- Renders buttons to add, cancel, or save changes.

## FrontPage.tsx

This file contains the main component for the front page.

### Hooks:
- `useState`: Hook to manage component state.
- `useContext`: Hook to access context data.

### Functions:
- `onUpdateConfig(content?: FrontPageContent[])`: Function to update the UI configuration.
- `addSavedFilter(content?: FrontPageContent)`: Function to add a saved filter.

### Rendering Logic:
- Renders loading indicator if data is loading or saving.
- Renders the front page content based on the UI configuration.
- Provides buttons to customize the front page content.

## Control.tsx

This file contains the component to control the front page content.

### Props:
- `content`: Front page content to be displayed.

### Rendering Logic:
- Renders different recommendation rows based on the content type.

## ThreeStateBoolean.tsx

This file contains the component for a three-state boolean input.

### Props:
- `id`: Identifier for the input.
- `value`: Current value of the input.
- `setValue`: Function to set the value of the input.
- `allowUndefined`: Flag to allow undefined value.
- `label`: Label for the input.
- `disabled`: Flag to disable the input.
- `defaultValue`: Default value for the input.
- `tooltip`: Tooltip for the input.

### Rendering Logic:
- Renders a three-state boolean input.

## Sources.tsx

This file contains components related to managing sources.

### SourcesEditor Component:
- Renders a modal to edit or add sources.
- Allows selection of available sources and editing options.

### SourcesList Component:
- Renders a list of sources with drag and drop functionality.
- Allows adding, editing, and removing sources.

### Props:
- Various props for configuring and managing sources.

### Rendering Logic:
- Renders forms and buttons to manage sources.

These are the components and their functionalities in the mentioned files.