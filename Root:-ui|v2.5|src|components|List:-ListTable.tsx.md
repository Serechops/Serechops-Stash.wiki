## `ListTable.tsx`

This file contains the `ListTable` component, which is used to render a table with selectable rows and customizable columns. Here's an explanation of its structure and functionality:

1. **Imports**: The file imports necessary modules and components from React, react-bootstrap, etc.

2. **Interfaces**:
   - `IColumn`: Defines the structure of a column in the table.
   - `IListTableProps`: Defines the props for the `ListTable` component.

3. **ColumnSelector Component**: 
   - This component renders a column selector dropdown for selecting columns to display in the table.
   - It utilizes `CheckBoxSelect` from "../Shared/Select" to allow users to toggle column visibility.

4. **ListTable Component**:
   - This component renders a table with selectable rows and customizable columns.
   - It receives props such as `items`, `columns`, `setColumns`, `allColumns`, `selectedIds`, `onSelectChange`, and `renderCell`.
   - The table dynamically renders columns based on the selected columns and the provided `renderCell` function.
   - Rows are selectable with checkboxes, and the selected row IDs are managed via the `selectedIds` prop.
   - The column selector dropdown allows users to customize which columns are visible in the table.
   - Each column header is clickable and toggles the visibility of its respective column.
   - The `renderCell` function is used to render custom content in each table cell.

5. **Example Usage**:

```jsx
import { ListTable } from "./ListTable";

// Inside a React component
<ListTable 
  items={items} 
  columns={columns} 
  setColumns={setColumns} 
  allColumns={allColumns} 
  selectedIds={selectedIds} 
  onSelectChange={handleSelectChange} 
  renderCell={renderTableCell} 
/>
```

### Explanation:

This will render a table with selectable rows and customizable columns based on the provided props. Users can select rows with checkboxes, customize column visibility, and the content of each cell is rendered using the renderCell function.