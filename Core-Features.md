# Core Features

## Real-Time Specification Preview

The extension provides a live, interactive preview of your API specifications.
* Multi-Format Support: Works with both YAML and JSON.
* Version Support: Compatible with Swagger 2.0 and OpenAPI 3.x.
* Instant Feedback: Changes reflect in the preview within 400ms of typing.


## Management of Unused Definitions

`swagger-view` helps keep your specifications clean by identifying orphaned components.
* **Detection**: Automatically finds definitions, schemas, parameters, and responses declared but never referenced via `$ref`.
* **Visual Status**: A top-level banner displays the total count of unused items.
* **Smart Deletion**: A "Delete All" feature uses a bottom-to-top deletion strategy, ensuring line numbers remain accurate during batch removals.
* **Metadata Cleanup**: Automatically removes associated comments like `# UNUSED:`.

## Deep Navigation
* **Source Button**: Every API endpoint in the preview includes a "Source" button. Clicking it jumps the editor cursor directly to the specific path and HTTP method (GET, POST, etc.) declaration.

* **Definition Mapping**: Clicking an unused definition in the preview panel navigates the editor to its exact declaration for quick review.