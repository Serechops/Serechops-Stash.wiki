## `.golangci.yml`

### Analysis Options
- Sets a timeout of 5 minutes (`5m`) for analysis runs.

### Linters Configuration
- Disables all linters by default and then selectively enables specific linters.
- Enables a default set of linters provided by golangci-lint.
- Adds additional linters specific to the stash project.
- Overrides settings for some project-specific linters.

### Project-Specific Linter Overrides
- **gofmt:** Disables the `simplify` option to keep code formatting as-is.

- **errorlint:** Configures errorlint linter settings.
  - Disables `errorf` to avoid wrapping certain errors unnecessarily.
  - Enables `asserts` and `comparison` checks.

- **revive:** Configures revive linter settings.
  - Ignores generated headers.
  - Sets severity to `error` with a confidence level of `0.8`.
  - Specifies error and warning codes.
  - Disables or enables specific rules according to project requirements.

- **rowserrcheck:** Configures rowserrcheck linter settings for packages.
  - Applies to the `github.com/jmoiron/sqlx` package.

This `.golangci.yml` file specifies options and linter configurations for running static analysis on Go code using golangci-lint. It allows fine-grained control over which linters are enabled and their settings, providing a way to enforce code quality standards and identify potential issues in the codebase.

**Manipulation Example:**
You can modify this file to add or remove linters, adjust settings, or override defaults based on your project's requirements. For example, to enable or disable a specific linter, you can add or remove its entry under the `enable` or `disable` sections respectively.
