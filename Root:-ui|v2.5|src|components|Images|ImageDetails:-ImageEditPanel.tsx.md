## `ImageEditPanel.tsx`

The `ImageEditPanel.tsx` file contains a React functional component responsible for rendering a form to edit image details. It includes fields for updating various properties of the image such as title, code, URLs, date, photographer, rating, galleries, studio, performers, tags, and details.

1. **Form Fields**:
   - Title: Allows editing the title of the image.
   - Code: Allows editing the scene code associated with the image.
   - URLs: Allows adding or removing URLs associated with the image.
   - Date: Allows selecting or entering the date of the image.
   - Photographer: Allows editing the photographer information.
   - Rating: Allows setting the rating of the image.
   - Galleries: Allows selecting galleries associated with the image.
   - Studio: Allows selecting the studio associated with the image.
   - Performers: Allows selecting performers associated with the image.
   - Tags: Allows selecting tags associated with the image.
   - Details: Allows entering additional details about the image.

2. **Form Submission and Deletion**:
   - Provides buttons to save changes and delete the image.
   - The "Save" button is disabled if there are no changes or if there are validation errors.
   - The "Delete" button triggers the deletion of the image.

3. **Form Validation and Submission**:
   - Uses `formik` for form management and validation.
   - Formik handles form validation, submission, and form state management.
   - Formik validates form fields based on defined Yup schema.
   - The form submission triggers the `onSave` function to update the image data.

4. **Keyboard Shortcuts**:
   - Registers keyboard shortcuts using `Mousetrap` library.
   - Shortcut "ss" submits the form.
   - Shortcut "dd" deletes the image.

### Example Modification:

Let's say you want to add a confirmation dialog before deleting the image. You can modify the `onDelete` function to show a confirmation dialog before deleting the image:

```typescript
import React, { useState } from "react";
import { Button, Form, Col, Row, Modal } from "react-bootstrap";
import { FormattedMessage, useIntl } from "react-intl";

interface IProps {
  image: GQL.ImageDataFragment;
  isVisible: boolean;
  onSubmit: (input: GQL.ImageUpdateInput) => Promise<void>;
  onDelete: () => void;
}

export const ImageEditPanel: React.FC<IProps> = ({
  image,
  isVisible,
  onSubmit,
  onDelete,
}) => {
  const [showDeleteConfirmation, setShowDeleteConfirmation] = useState(false);
  const intl = useIntl();

  const handleDelete = () => {
    setShowDeleteConfirmation(true);
  };

  const confirmDelete = () => {
    onDelete();
    setShowDeleteConfirmation(false);
  };

  const cancelDelete = () => {
    setShowDeleteConfirmation(false);
  };

  return (
    <>
      <Modal show={showDeleteConfirmation} onHide={cancelDelete}>
        <Modal.Header closeButton>
          <Modal.Title>
            <FormattedMessage id="confirm_delete_title" />
          </Modal.Title>
        </Modal.Header>
        <Modal.Body>
          <FormattedMessage id="confirm_delete_message" />
        </Modal.Body>
        <Modal.Footer>
          <Button variant="secondary" onClick={cancelDelete}>
            <FormattedMessage id="cancel" />
          </Button>
          <Button variant="danger" onClick={confirmDelete}>
            <FormattedMessage id="delete" />
          </Button>
        </Modal.Footer>
      </Modal>

      {/* Existing content of ImageEditPanel */}

      <Button
        className="edit-button"
        variant="danger"
        onClick={handleDelete}
      >
        <FormattedMessage id="actions.delete" />
      </Button>
    </>
  );
};
```

### Explanation:

This modification adds a confirmation dialog that appears when the user clicks the "Delete" button. The dialog asks for confirmation before deleting the image.