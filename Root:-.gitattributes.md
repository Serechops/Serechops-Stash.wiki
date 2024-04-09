## `.gitattributes`

### Go Modules
- Specifies that `go.mod` and `go.sum` files should use LF (linefeed) line endings.

### Go Source Files
- Specifies that all `.go` files should use LF line endings.

### Vendor Directory
- Excludes the `vendor` directory from line ending normalization.

### UI Source Files
- Specifies that TypeScript and SCSS files within the `ui/v2.5` directory should use LF line endings.

This `.gitattributes` file specifies how Git should handle line endings for different types of files in the repository, ensuring consistency across platforms.

**Manipulation Example:**
If you want to change the line ending normalization behavior or add similar rules for other file types, you can modify this file accordingly. For example, you can specify line ending settings for additional file extensions or directories as needed.
