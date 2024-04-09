## `string.prototype.replaceall.d.ts`

This TypeScript declaration file provides type definitions for the `string.prototype.replaceall` module, which extends the functionality of the `String` object by adding a `replaceAll` method. The `replaceAll` method allows replacing all occurrences of a specified string or regular expression within the string with a replacement string or the result of a provided function.

The module exports the following:

- `replaceAll`: The main function that replaces all occurrences of a specified string or regular expression within the string with a replacement string or the result of a provided function.
- `getPolyfill`: A function that returns the polyfill implementation of `replaceAll`.
- `implementation`: A function that returns the implementation of `replaceAll`.
- `shim`: A function that applies the polyfill to the `String` prototype if needed.

**Example Usage:**

```typescript
import replaceAll from "string.prototype.replaceall";

const inputString = "hello world hello";

// Replace all occurrences of "hello" with "hi"
const replacedString = replaceAll(inputString, "hello", "hi");

console.log(replacedString); // Output: "hi world hi"
```

### Explanation:

In this example, the replaceAll function from the string.prototype.replaceall module is used to replace all occurrences of the substring "hello" with "hi" in the input string.
