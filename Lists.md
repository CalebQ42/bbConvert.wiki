# [ol], [ul], [number], and [bullet]
These tags create either a numbered list or bulleted list
## Usage
For all lists then items in the list are separated by either newlines or asterisks (*).

The [ol] and [number] tags creates an ordered (numbered) list:

    [ol]
    Item 1
    *Item 2
    [/ol]
    [number]
    Item 1
    *Item 2
    [/number]

The [ul] and [bullet] tags creates an unordered (bulleted) list:

    [ul]
    Item 1
    *Item 2
    [/ul]
    [bullet]
    Item 1
    *Item 2
    [/bullet]

## Tips
If you put a list inside of another list then you get multiple levels:

    [ul]
    *This is a test
    [ol]*Item 1 *Item 2[/ol]
    [/ul]

## Bugs
At the moment if there is an empty tag `[]` inside the list the the entire list won't display.  
If there is a lone list tag `[ul], [ol], [bullet], or [number]` inside the list then it won't be properly processed so the unprocessed text will be outputed.