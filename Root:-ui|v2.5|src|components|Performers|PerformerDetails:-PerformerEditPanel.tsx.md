## `PerformerEditPanel.tsx`

This file contains a React functional component called `PerformerEditPanel`, which serves as a form for editing performer details. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, React Bootstrap, React Intl, and other custom utilities.

2. **Props**:
   - `performer`: Partial data of a performer to be edited.
   - `isVisible`: Boolean indicating whether the edit panel is visible.
   - `onSubmit`: Function triggered when the form is submitted, taking performer data as a parameter.
   - `onCancel`: Optional function triggered when the cancel button is clicked.
   - `setImage`: Function to set performer image.
   - `setEncodingImage`: Function to set the encoding image.

3. **Editing State**:
   - `scraper`: State variable to store the selected scraper or stash box.
   - `newTags`: State variable to store new tags scraped from the performer.
   - `isScraperModalOpen`: State variable to control the visibility of the scraper modal.
   - `isLoading`: State variable to indicate whether data is being loaded.

4. **Form Handling**:
   - Formik library is used for managing form state, validation, and submission.
   - Formik hook `useFormik` is used to initialize form values, validation schema, and submission handler.
   - Various utility functions for handling form fields like text input, select input, date input, etc., are defined.

5. **Side Effects**:
   - Various `useEffect` hooks are used to handle side effects like setting up hotkeys, loading data, etc.

6. **Rendering Functions**:
   - Functions to render different form fields, buttons, and modal components are defined.
   - These functions are used within the main component to render the form elements.

7. **Component JSX**:
   - The main JSX of the component renders the form elements using the rendering functions defined earlier.
   - It includes inputs for performer details such as name, aliases, gender, birthdate, country, etc.
   - Buttons for saving, canceling, scraping with a scraper, and clearing image are also included.

### Example Modification:

To add a new input field for the performer's ethnicity, follow these steps:

1. **Modify Props**:
   - If necessary, update the `IPerformerDetails` interface to include the ethnicity field in the `performer` object.

2. **Update Initial Values**:
   - Update the `initialValues` object to include the ethnicity field with a default or empty value.

3. **Render Ethnicity Field**:
   - Implement a new rendering function for the ethnicity field similar to other input fields.
   - Add this rendering function to the JSX structure of the component.

4. **Handle Formik Changes**:
   - Update the `schema` object to include validation rules for the ethnicity field.
   - Ensure the formik validation and submission handler are updated to handle changes in the ethnicity field.

#### Example Modification Code:

```jsx
// Within the renderField function or similar rendering function
function renderEthnicityField() {
  const title = intl.formatMessage({ id: "ethnicity" });
  const control = (
    <Form.Control
      type="text"
      {...formik.getFieldProps("ethnicity")}
      placeholder={intl.formatMessage({ id: "enter_ethnicity" })}
    />
  );

  return renderField("ethnicity", title, control);
}

// Within the main JSX of the component
{renderEthnicityField()}
```

### Explanation:
By following these steps, you can add a new input field for the performer's ethnicity to the `PerformerEditPanel` component.