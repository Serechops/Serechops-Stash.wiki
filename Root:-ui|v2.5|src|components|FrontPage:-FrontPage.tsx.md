## `FrontPage.tsx`

This file contains the main component for the front page of the application, responsible for rendering the configured content.

## FrontPage Component:

### State:
- `isEditing`: Boolean state to track whether the user is currently in edit mode.
- `saving`: Boolean state to track whether the UI configuration is being saved.

### Hooks:
- `useConfigureUI`: Custom hook for configuring the UI settings.
- `useToast`: Custom hook for displaying toast messages.
- `useScrollToTopOnMount`: Custom hook for scrolling to the top of the page on component mount.

### Context:
- `ConfigurationContext`: Context for accessing the UI configuration settings.

### Functions:
- `onUpdateConfig(content?: FrontPageContent[])`: Function to handle updating the UI configuration. It toggles off the edit mode, saves the updated configuration, and displays error messages if any.
- `generateDefaultFrontPageContent(intl)`: Function to generate default front page content based on the provided internationalization instance.

### Rendering Logic:
1. If the UI configuration is still loading or being saved, it renders a loading indicator.
2. If the component is in edit mode (`isEditing`), it renders the `FrontPageConfig` component, allowing the user to customize the front page content.
3. If the UI configuration is not available or has no front page content, it generates default content and updates the UI configuration accordingly.
4. It renders the front page content using the `Control` component for each item in the front page content array.
5. It renders a button to enable editing mode (`isEditing`) when clicked.

#### Example of Usage:
```jsx
<FrontPage />
```

### Explnation:

In this example, the FrontPage component is rendered to display the configured content on the front page.