## `ParserField.ts`

This file defines a class called `ParserField`, which represents different fields that can be parsed from a string. Each field has a name and an optional helper text.

### Class Structure:

1. **Properties**:
   - `field`: A string representing the name of the field.
   - `helperText`: An optional string providing additional information about the field.

2. **Constructor**:
   - Initializes the `field` and `helperText` properties of the instance.

3. **Methods**:
   - `getFieldPattern()`: Returns a string pattern representing the field in curly braces.

4. **Static Fields**:
   - Static instances of `ParserField` representing common fields such as title, extension, rating, performer, studio, tag, and various date formats.
   - `validFields`: An array containing all valid `ParserField` instances.
   - `fullDateFields`: An array containing `ParserField` instances representing full date formats.

### Example Usage:

```typescript
const field = new ParserField("title", "This is the title field");
console.log(field.getFieldPattern()); // Output: {title}

console.log(ParserField.Title); // Output: ParserField { field: 'title', helperText: undefined }
console.log(ParserField.Ext.helperText); // Output: "File extension"
```

### Explanation:
This class can be used to define and manage different parsing fields in a parser or processing logic.