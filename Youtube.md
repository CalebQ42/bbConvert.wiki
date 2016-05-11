# [youtube]
This is used to add an embedded youtube video.
## Usage
You always put either the video URL or the video ID in between the tags:

    [youtube]https://www.youtube.com/watch?v=D91T-B-PVE0[/youtube]
    [youtube]https://youtu.be/D91T-B-PVE0[/youtube]
    [youtube]D91T-B-PVE0[/youtube]

You can adjust the size of the video with a starting parameter in the form widthxheight (By default the size is in pixels, but it can also be in percentage of the page):

    [youtube=500x20%]D91T-B-PVE0[/youtube]

You can also change the size with the the width= and height= parameters:

    [youtube width=500 height=20%]D91T-B-PVE0[/youtube]

You can adjust if the video is on the left or right side of the page with right or left:

    [youtube right]D91T-B-PVE0[/youtube]
    [youtube left]D91T-B-PVE0[/youtube]