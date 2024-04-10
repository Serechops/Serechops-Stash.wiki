## `SceneParserRow.tsx`

This file contains a React component called `SceneParserRow`, which represents a row in the scene parser table. Each row corresponds to a parsed scene filename and provides options to edit various attributes of the scene.

1. **Imports**: 
   - React and necessary components are imported, along with utility functions from lodash-es and Stash app components.
   - GraphQL types related to scene parsing are imported as well.

2. **Component Structure**:
   - The component defines several helper classes and functions to manage the parsing result for each scene attribute.
   - It renders a table row (`<tr>`) containing fields for each attribute such as title, date, rating, performers, tags, and studio.
   - Each field includes options to toggle editing mode, display original and edited values, and select values from dropdowns (in case of rating, performers, tags, and studio).

3. **Parsing Result Management**:
   - The `SceneParserResult` class encapsulates the parsing result for each scene, providing methods to determine if any attribute has been changed and to convert the result into a format suitable for updating the scene data.

4. **UI Interaction**:
   - Users can edit scene attributes directly in the table rows by toggling editing mode and entering values.
   - Changes made to the parsing result are reflected in the UI in real-time.

5. **Example Usage**:

```jsx
import { SceneParserRow } from "./SceneParserRow";

// Inside a React component
<SceneParserRow 
  scene={scene} 
  onChange={(changedScene) => handleSceneChange(changedScene)} 
  showFields={showFields} 
/>
```

This will render a row in the scene parser table corresponding to the provided scene data.


### Modification Example:

Suppose we want to add a new field for the scene's language. We can modify the `SceneParserResult` class to include a new `language` attribute and update the rendering logic accordingly:

```jsx
// Inside the SceneParserResult class
public language: ParserResult<string> = new ParserResult<string>();

constructor(
  result: ParseSceneFilenamesQuery["parseSceneFilenames"]["results"][0]
) {
  // Existing code...

  this.language.setOriginalValue(this.scene.language ?? undefined);
  this.language.setValue(result.language ?? undefined);
}

public isChanged() {
  // Existing code...

  return (
    // Existing conditions...
    this.language.isSet ||  // Add condition for language
  );
}

public toSceneUpdateInput() {
  // Existing code...

  return {
    // Existing properties...
    language: this.language.isSet ? this.language.value : undefined,
  };
}
```

Then, update the rendering logic in the SceneParserRow component to include the new language field:
```
// Inside the SceneParserRow component rendering logic
{props.showFields.get("Language") && (
  <SceneParserStringField
    key="language"
    className="parser-field-language input-control text-input"
    parserResult={props.scene.language}
    onSetChanged={(isSet) =>
      onLanguageChanged(isSet, props.scene.language.value ?? "")
    }
    onValueChanged={(value) =>
      onLanguageChanged(props.scene.language.isSet, value)
    }
  />
)}
```

### Explanation:
This modification adds a new field for editing the scene's language in the scene parser table.
