## `.mockery.yml`

### Directory Configuration
- Specifies the directory containing the interfaces to be mocked.
  - Directory: `./pkg/models`

### Interface Name Pattern
- Defines a regular expression pattern to match the names of interfaces to be mocked.
  - Pattern: `.*ReaderWriter`
  - Matches interface names ending with "ReaderWriter".

### Output Package Configuration
- Specifies the package name for the generated mocks.
  - Package Name: `mocks`

### Output Directory Configuration
- Specifies the directory where the generated mock files will be saved.
  - Output Directory: `./pkg/models/mocks`

This `.mockery.yml` file configures the generation of mock implementations for interfaces in the specified directory. It defines the directory containing interfaces, the pattern for interface names, the package name for generated mocks, and the output directory for saving the generated mock files.

**Manipulation Example:**
You can modify this file to change the directory, interface name pattern, output package name, or output directory as needed. For example, you can adjust the interface name pattern to match different interface names or change the output directory to a different location in your project structure.
