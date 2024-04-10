## `Manual.tsx`

The `Manual.tsx` file defines a modal component for displaying a manual or help documentation. It contains tabs for different sections of the manual and renders Markdown content for each section.

1. **Component Structure**:
   - The component renders a `Modal` from react-bootstrap to display the manual.
   - Inside the modal body, it uses a `Tab.Container` to manage tabs and their corresponding content.

2. **Tab Navigation**:
   - Each tab represents a section of the manual and is rendered using `Nav.Item` and `Nav.Link` components from react-bootstrap.
   - Clicking on a tab updates the active tab using the `activeKey` prop of `Tab.Container`.

3. **Markdown Content**:
   - For each tab, a `Tab.Pane` is rendered to display Markdown content fetched from the specified file paths.
   - Markdown content is rendered using the `MarkdownPage` component, which is assumed to render Markdown content.

4. **Intercepting Link Clicks**:
   - The component intercepts clicks on links within the manual content to update the active tab accordingly.
   - When a link pointing to another section of the manual is clicked, the active tab is updated to the corresponding section.

### Example Modification:

Let's say you want to add a button to close the modal at the bottom of the manual. Here's how you can modify the `Manual` component:

```typescript
<Modal.Body>
  {/* Existing content */}
</Modal.Body>
<Modal.Footer>
  <Button variant="secondary" onClick={onClose}>Close</Button>
</Modal.Footer>
```
### Explanation:

1. Modal Footer:
* Added a Modal.Footer component to contain the close button.
2. Close Button:
* Added a close button with the text "Close".
* Attached the onClose function as the onClick handler to close the modal when clicked.

This modification adds a button to close the modal at the bottom of the manual, providing users with an additional option to dismiss the modal.