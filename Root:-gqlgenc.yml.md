## `gqlgenc.yml`

### Configuration for gqlgen

- The `.gqlgenc.yml` file is used to configure gqlgen, a GraphQL code generator for Go.
- It defines various settings related to schema generation, model generation, resolvers, and struct tags.

### Schema
- The `schema` section specifies the locations of GraphQL schema files. These files are used as input to generate Go code.

### Execution
- The `exec` section specifies the filename for the generated executable Go code.

### Model
- The `model` section specifies the filename for the generated models Go code.

### Resolver
- The `resolver` section specifies the filename and type for the resolver Go code.

### Struct Tag
- The `struct_tag` option specifies the struct tag used in generated Go code.

### Autobind
- The `autobind` section specifies packages to auto-bind. This means gqlgen will generate resolvers for types defined in these packages.

### Models
- The `models` section defines custom mappings between GraphQL types and Go types. It also specifies which fields should have resolver methods generated.

Overall, the `.gqlgenc.yml` file provides a way to configure gqlgen for generating GraphQL-related code in Go projects.
