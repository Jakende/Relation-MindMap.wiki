# Import Functionality

Relation-MindMap supports importing mind maps from Markdown (.md) and JSON (.json) formats.

## Markdown Import
- Use hierarchical lists with indentation to define node relationships
- Supported syntax:
  ```
  - Parent Node
      - Child Node 1
      - Child Node 2
  ```
- Add relationships using arrow notation: `Node A -> Node B : Relation Type`

## JSON Import
- Requires specific structure with `nodes` and `links` arrays
- Example:
  ```json
  {
    "nodes": [
      {"id": "Node1"},
      {"id": "Node2"}
    ],
    "links": [
      {"source": "Node1", "target": "Node2", "type": "relation"}
    ]
  }
  ```

For detailed format specifications, see [Import Formats](Importformate.md).

# Output and Export Options

## Export Formats
1. **Markdown (.md)**:
   - Preserves hierarchical structure using indentation
   - Includes relationship definitions
   - Compatible with text editors and version control

2. **JSON (.json)**:
   - Full representation of nodes and relationships
   - Suitable for data processing and integration
   - Preserves all metadata and settings

## Export Process
1. Click the export button (📁) in top-right corner
2. Select desired format (Markdown or JSON)
3. File will download automatically

## Print and Sharing
- Use browser print function (Ctrl+P/Cmd+P) to create PDF versions
- Share exported files via email or cloud services
