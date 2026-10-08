# Generating Output with Climate Explorer
### Render Properties

When generating output, there are several properties that control how the content is rendered:

* **Output** — controls the type of output.
* **In Table of Contents** — enables listing in the table of contents.
* **Content Title** — the title of the output.
* **Title Font Size (pt)** — point size of text in plot titles.
* **Layout** — defines how the output is laid out on the page.
* **Placement** — controls where the output is placed in the document.
* **Units** — specifies the temperature units for plots.

![](<images/Climate Explorer Render Properties.png>)

#### Output Types

Climate Explorer is designed to output four different types of information controlled by the `Output` property:

1. **Plot** — plots the result of a database query.
2. **Image** — displays an external image (JPEG, PNG, etc.).
3. **Map** — displays a map associated with climate stations.
3. **MD** — imports markdown files to allow for descriptions of the above.

![](<images/Climate Explorer Output Types.png>)

#### In Table of Contents

This is a Boolean value that enables the output title to be displayed on the Table of Contents page. 

![](<images/In Table of Contents Property.png>)

#### Content Title

A text field for labeling the content in the table of contents. 

#### Title Font Size (pt) 

This property only affects the title on the top of graphs. The value is in points where 72 points is equivalent to one inch.

#### Layout

Climate Explorer is page oriented such that everything done is relative to a specific page which is different from a word processor where the document is a continuous stream and the pagination happens when the document is rendered. Climate Explorer is designed to create a letter sized (8 1/2" x 11") document specifically to the Kindle specification for a paperback book. The `Layout` property specifies how the page is divided:

* **Full** — the output fills the full page which has a portrait aspect ratio.
* **Half** — the output fills either the top or bottom half of the page and have a landscape aspect ratio.
* **Quarter** — the output fills one quadrant of the page which all have portrait aspect ratios. 

![](<images/Layout Property.png>)

The aspect ratio affects outputs differently. 

* Plot and Maps — are always have a landscape aspect, so they will draw horizontally in Half layouts, and will rotate in the other layouts. The rotation depends on the page number. Odd pages (right side of book) force counterclockwise rotation to keep the base of the image on the outside border of the book. Even pages do the opposide.
* Images — the aspect of an image is unknown until it is rendered, and rotation happens when the result is to use the maximum space allotted to the layout. Direction of rotation follows the same rules as plots and maps.
* Markdown — is always rendered top to bottom regardless of the layout.

The `Export` icon on the toolbar will output pages as images in a book folder. Using that feature, here are some pages that illustrate the layouts and corresponding rotation effects as displayed in the File Explorer:

![](<images/Layout Rotations.png>)



