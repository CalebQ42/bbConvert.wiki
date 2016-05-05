# The Basics of BBCode
<a href="https://en.wikipedia.org/wiki/BBCode">BBCode Wikipedia page</a>

BBCode is a simple way to format text, often used in forums and other places where people may not know how to write HTML. For the most part, I've tried to keep everything standard BBCode with some additions to make formatting easier for non-programmers.

### What is a tag?
A tag tells the program that converts the BBCode into browser readable HTML how to format text, and what exactly to format. A tag always is surrounded by brackets and has something inside (ex: [b]). Of course you also have to express when you want that effect to stop, so you have to add an ending tag. An ending tag is almost exactly like a normal tag, except the insides start with a forward slash (ex: [/b]).

What's actually inside of the tag is what text to format. If you were to do `[bold]Hello[/bold]` then you would get "**Hello**" and if you do `[bold]Hello[/bold], my name is James` then you get "**Hello**, my name is James".

Some tags take in values in the tags that allows you to do fancy stuff with with your text. One simple tag that takes in a value is color; you can guess what the value is. If you do `[color=red]I am red[/color]` you would get "![I am red](https://lh3.googleusercontent.com/xBirxRnz0HLS7P7uMswux3wo1FuRSct6hgWpePUUsLDWUdUMwla4QWwTYSacE7tOp3V2FNZ5I6lZfqMF5emPiUIFEw4D_0n7WCWWvU_XM3Zcw3rjmXy_VGdjBD8ndDm4BbuvKfMUWDAQpvdDzQE3joHrML3t-E2Qk28hRjRZWxbJe7_n5Ap0LZS6TFOcjagQVTTmibVh8Uq4HcMio_q6k20Gh5KfbZTbx6LU99471D8ZVKd3GlrG-ECXfJrR5QTVnwV4kc3Y7ukCE7sVfbDRETFhnv1q8cm8WzheRBkNmxc-NRl3rGb5eBoCRSZfVsMkarTsJOixOpnQ1P9yZ4C5eMdxauTUkmUXXGk1m5el5f5oeGwB_sROW54Bpjky4Bk5GWORfKizBmXlxzPACwuR7g0Z-Dy4m38j4VD5veimkAlZT8GOSxz0YsQDEhbE-u1kI7tARRn_sEO1h2YchatRmOIxeqdCQoC0ORrEy0FUKFVr5wW_iTOw7qzDKyUmka34x96Purq0mNkHtvH_lVgVzqXEDqAWP5t013aHYUmuzY8Y93sFuRwderiZmJhZs-sH4jvl=w60-h19-no)"(sorry about the background). Some tags can take in multiple values, which you'll find in the tag's page.