You can use the following code to show the content of the data.

```tsx
import { IResourceComponentsProps, useOne, useShow } from "@refinedev/core";
import { Show } from "@ferdiunal/refinedev-shadcn-ui";

export interface ICategory {
    id: number;
    title: string;
}

export interface IPost {
    id: number;
    title: string;
    content: string;
    status: "published" | "draft" | "rejected";
    category: { id: number };
}

export const PostShow: React.FC<IResourceComponentsProps> = () => {
    const { queryResult } = useShow<IPost>();
    const { data } = queryResult;
    const record = data?.data;

    const { data: categoryData, isLoading: categoryIsLoading } =
        useOne<ICategory>({
            resource: "categories",
            id: record?.category.id || "",
            queryOptions: {
                enabled: !!record,
            },
        });

    return (
        <Show>
            <Show.Row title="ID" content={record?.id as number} />
            <Show.Row title="Title" content={record?.title} />
            <Show.Row
                title="Category"
                content={
                    categoryIsLoading ? "Loading..." : categoryData?.data.title
                }
            />
            <Show.Row title="Content" content={record?.content} />
        </Show>
    );
};
```

---

# Row

You can use the following code to show the data content

```tsx
<Show.Row title="ID" content={record?.id as number} />
```

### Props

| props   | type                          | description      |
| ------- | ----------------------------- | ---------------- |
| title   | string                        | Content of Title |
| content | string \| number \| undefined | Content in data  |
