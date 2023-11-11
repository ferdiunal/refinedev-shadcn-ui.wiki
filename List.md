You can use the following code example to list the data.

```tsx
import { FC } from "react";
import { useTable } from "@refinedev/react-table";
import {
    Shadcn,
    List,
    Table,
    TableFilterProps,
} from "@ferdiunal/refinedev-shadcn-ui";

import { Edit, Eye, Trash2 } from "lucide-react";

export const PostList: FC = () => {
    const table = useTable({
        columns: [],
    });

    return (
        <List>
            <Table table={table}>
                <Table.Column
                    dataIndex={"select"}
                    accessorKey="id"
                />
                <Table.Column
                    header={"ID"}
                    dataIndex={"id"}
                    accessorKey="id"
                />
                <Table.Column
                    header={"Title"}
                    dataIndex={"title"}
                    accessorKey="title"
                />
                <Table.Column
                    header={"Status"}
                    dataIndex={"status"}
                    accessorKey="status"
                />
                <Table.Column
                    header={"CreatedAt"}
                    dataIndex={"createdAt"}
                    accessorKey="createdAt"
                />
                <Table.Column
                    dataIndex={"actions"}
                    accessorKey={"id"}
                    cell={({ row: { original } }) => (
                        <Table.Actions>
                            <Table.ShowAction
                                title="Detail"
                                row={original}
                                resource="posts"
                                icon={<Eye size={16} />}
                            />
                            <Table.EditAction
                                title="Edit"
                                row={original}
                                resource="posts"
                                icon={<Edit size={16} />}
                            />
                            <Table.DeleteAction
                                title="Delete"
                                row={original}
                                withForceDelete={true}
                                resource="posts"
                                icon={<Trash2 size={16} />}
                            />
                        </Table.Actions>
                    )}
                />
            </Table>
        </List>
    );
};
```
