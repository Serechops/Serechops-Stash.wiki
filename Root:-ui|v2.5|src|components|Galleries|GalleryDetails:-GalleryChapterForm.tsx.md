## `GalleryChapterForm.tsx`

The `GalleryChapterForm.tsx` file contains a React functional component `GalleryChapterForm` responsible for rendering a form used to create or edit gallery chapters. Here's a breakdown of its structure and functionality:

1. **Component Props**:
   - `galleryID`: The ID of the gallery associated with the chapter.
   - `chapter`: Optional. Represents the chapter being edited. If undefined, the form is in create mode.
   - `onClose`: Callback function invoked when the form is closed.

2. **Initialization**:
   - Initializes various hooks and utilities such as `useIntl`, `useFormik`, and validation schemas from the Yup library.
   - Sets up initial form values based on the provided `chapter` or default values.

3. **Form Submission**:
   - Defines an `onSave` function triggered when the form is submitted.
     - Handles both creation and update of chapters by calling appropriate GraphQL mutations (`galleryChapterCreate` or `galleryChapterUpdate`).
     - Displays error messages using a toast notification if the operation fails.
     - Invokes the `onClose` callback to close the form after submission.

4. **Form Deletion**:
   - Defines an `onDelete` function triggered when the delete button is clicked.
     - Deletes the chapter by calling the `galleryChapterDestroy` mutation.
     - Displays error messages using a toast notification if the operation fails.
     - Invokes the `onClose` callback to close the form after deletion.

5. **Form Rendering**:
   - Utilizes the `Formik` library for form management and validation.
   - Renders input fields for chapter title and image index using the `renderInputField` function.
   - Displays buttons for saving, canceling, and deleting the chapter based on the form's state and mode (create or edit).

### Example Modification:

Let's say you want to add a new input field for chapter description. Here's how you can modify the script:

```typescript
// Add the following code snippet after the `initialValues` definition

const initialValues = {
  title: chapter?.title ?? "",
  image_index: chapter?.image_index ?? 1,
  description: chapter?.description ?? "",
};

// Update the schema definition to include the new field

const schema = yup.object({
  title: yup.string().ensure(),
  image_index: yupInputNumber()
    .integer()
    .moreThan(0)
    .required()
    .label(intl.formatMessage({ id: "image_index" })),
  description: yup.string().ensure(),
});
```

### Explanation:

1. Initialization:
* Adds a new field description to the initialValues object, setting its value to the existing chapter's description or an empty string.

2. Validation Schema:
* Extends the Yup schema to include validation rules for the description field.

3. Form Rendering:
* Updates the renderInputField function to include the new field, allowing users to input chapter descriptions.