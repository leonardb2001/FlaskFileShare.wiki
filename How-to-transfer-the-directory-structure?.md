
# Format

    {
        "<id>": {
            "name": "<name>",
            "path": "<path>",
            "type": "<'d'|'f'>",             /* 'd' for directory, 'f' for file */
            "children": ["<id>", ...]        /* not necessary if type is "file" */
        },
        ...
    }

# Example

- `Hinweise.pdf`
- `Mitschnitte/`
    - `Vorlesung1.mp4`
    - `Vorlesung2.mp4`

    {
        "8wb302bsn28lsi20": {
            "name": "Hinweise.pdf",
            "
