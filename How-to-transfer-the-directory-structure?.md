# Option 1

    {
        "files": {
            "<file-id>": {
                "name": "<filname>",
                "path": "<path/to/file>"
            },
            ...
        },
        "dirs": {
            "<dir-path>": {
                "name": "<dir-name>",
                "files": ["<file-id>", ...],
                "dirs": ["<dir-path>", ...]
            },
            ...
    }

## Pros
- very easy to process for frontend
- adapts better as [normalized state](https://redux.js.org/recipes/structuring-reducers/normalizing-state-shape/) (good for use with redux-resource)

## Cons


# Option 2

    {
        "<id>": {
            "name": "<name>",
            "path": "<path>",
            "type": "<'directory'|'file'>",
            "children": ["<id>", ...]        /* not necessary if type is "file" */
        },
        ...
    }

# Option 3

    [
        {
            "name": "<name>",
            "path": "<path>",
            "type": "<'directory'|'file'>",
            "children": [
                {...},
                ...
            ]
        },
        ...
    ]

