## `.gqlgenc.yml`

### Model Configuration
- Specifies the package and filename for generated GraphQL models.
  - Package: `graphql`
  - Filename: `./pkg/scraper/stashbox/graphql/generated_models.go`

### Client Configuration
- Specifies the package and filename for the generated GraphQL client.
  - Package: `graphql`
  - Filename: `./pkg/scraper/stashbox/graphql/generated_client.go`

### Models Definition
- Defines additional custom models:
  - **Date:** Represents a GraphQL string type.
  - **SceneDraftInput:** Refers to a custom GraphQL input type defined in the stash project.

### Endpoint Configuration
- Specifies the GraphQL endpoint URL for generation purposes.
  - URL: `https://stashdb.org/graphql`
  - Used for generating client code based on the provided GraphQL schema.

### Query Definition
- Defines the location of GraphQL schema files to be used for code generation.
  - Searches for GraphQL schema files in the `./graphql/stash-box/` directory.

### Generation Settings
- Specifies various generation settings:
  - **clientV2:** Disables generation of the clientV2 feature.
  - **clientInterfaceName:** Defines the name of the client interface as `StashBoxGraphQLClient`.

This `.gqlgenc.yml` file configures the generation of GraphQL models and clients based on a specified GraphQL schema. It defines settings related to model generation, client generation, custom models, GraphQL endpoint, schema query location, and generation options.

**Manipulation Example:**
You can modify this file to customize the package names, file paths, endpoint URLs, and generation settings according to your project requirements. For example, you can change the GraphQL endpoint URL to point to a different GraphQL server or adjust the query definition to include additional schema files for generation.
