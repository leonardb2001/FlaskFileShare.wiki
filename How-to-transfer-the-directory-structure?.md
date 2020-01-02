
# Format

    [
        {
            "id": "<id>",
            "name": "<name>",
            "path": "<path>",
            "type": "<'d'|'f'>",             /* 'd' for directory, 'f' for file */
            "children": ["<id>", ...]        /* not necessary if type is "file" */
        },
        ...
    ]

# Example

The tree:

- `Hinweise.pdf`
- `Mitschnitte/`
    - `Vorlesung1.mp4`
    - `Vorlesung2.mp4`

...would be encoded as:

    [
        {
            "id": "8wb302bsn28lsi20",
            "name": "Hinweise.pdf",
            "path": "Hinweise.pdf",
            "type": "f"
        },
        {
            "id": "n9an3l2kd8sna92n",
            "name": "Mitschnitte",
            "path": Mitschnitte",
            "type": "d",
            "children": [
                "9aw211j9abbslwei",
                "0anvhd73g1dssu50"
            ]
        },
        {
            "id": "9aw211j9abbslwei",
            "name": "Vorlesung1.mp4",
            "path": "Mitschnitte/Vorlesung1.mp4",
            "type": "f"
        },
        {
            "id": "0anvhd73g1dssu50",
            "name": "Vorlesung2.mp4",
            "path": "Mitschnitte/Vorlesung2.mp4",
            "type": "f"
        }
    ]

