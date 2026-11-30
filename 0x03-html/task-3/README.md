# Task 3: Schedule Page and Multimedia

## 1. HTML Tables

An HTML table is used to organize information into rows and columns.

The `<table>` element creates the table. The `<caption>` element gives the table a title. The `<thead>` contains the heading row, while `<tbody>` contains the main table data.

The `<th>` element defines a heading cell. The `scope` attribute helps screen readers understand whether a heading applies to a column or a row.

In my schedule page, I used a table to display the café's weekly activities, times, and locations.

## 2. Figure and Figcaption

The `<figure>` element groups content such as an image or illustration. The `<figcaption>` element provides a caption describing that content.

I used figure and figcaption to display coffee-related images with descriptions.

## 3. Video and Audio

The `<video>` element displays a video on a webpage. The `controls` attribute provides playback controls such as play, pause, and volume.

The `<audio>` element allows visitors to listen to audio directly on a webpage.

The `<source>` element specifies the media file and its MIME type. For example:
- MP4 video uses `type="video/mp4"`.
- MP3 audio uses `type="audio/mpeg"`.

Fallback text helps users whose browsers do not support the media element. Download links also allow visitors to access the media files.

I used a coffee ceremony video and extracted its audio as a separate MP3 file.

## 4. Iframe

The `<iframe>` element embeds another webpage or external resource inside the current webpage.

I used an iframe to embed a Google Maps view. The `title` attribute describes the embedded content for accessibility.

## 5. Blockquote and Cite

The `<blockquote>` element represents a quotation or extended passage from another source.

The `cite` attribute can provide the URL of the source. A visible source credit helps readers identify where the information came from.

## 6. Pre and Code

The `<pre>` element displays preformatted text, preserving spaces and line breaks.

The `<code>` element identifies text as computer code.

I used these elements to display an HTML code example on the schedule page.

## 7. Media Credits

The coffee ceremony video and its extracted audio are stored locally in the website's media folder.

The audio is extracted from the same video, so both files contain the same recording.

## 8. What I Learned

- How to create accessible HTML tables.
- How to use figure and figcaption.
- How to add video and audio to a webpage.
- How to embed external content using iframe.
- How to use blockquote, cite, pre, and code.
- How to organize local media files in a website project.
