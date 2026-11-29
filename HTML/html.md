# HTML - Hyper Text Markup Language

HTML is the standard markup language for creating web pages and web applications.

## 1) Basic Structure of an HTML Document

```html
<!DOCTYPE html> 
<html>
<head>
    <title>Page Title</title>
</head>
<body>
    <h1>This is a Heading</h1>
    <p>This is a paragraph.</p>
</body>
</html>

```
- `<!DOCTYPE html>`: Declares the document type and version of HTML.
- `<html>`: The root element of an HTML page.
- `<head>`: Contains meta-information about the document, such as the title and links to stylesheets.
- `<title>`: Sets the title of the page, which appears in the browser tab.
- `<body>`: Contains the content of the document, such as text, images, and links.

## 2) Common HTML Tags
  
- `<h1>` to `<h6>`: Heading tags, where `<h1>` is the highest level and `<h6>` is the lowest.
- `<p>`: Paragraph tag, used for blocks of text.
- `<a>`: Anchor tag, used to create hyperlinks.
- `<img>`: Image tag, used to embed images in the document.
- `<ul>` and `<ol>`: Unordered and ordered list tags, respectively.
- `<li>`: List item tag, used within `<ul>` and `<ol>` to define individual list items.
- `<div>`: Division tag, used to group elements for styling or scripting purposes.
- `<span>`: Inline container tag, used to group inline elements for styling or scripting purposes.

## 3) Attributes
Attributes provide additional information about HTML elements. They are always included in the opening tag and usually come in name/value pairs.
Example:
```html
<a href="https://www.example.com">Visit Example</a>
```
In this example, `href` is an attribute of the `<a>` tag that specifies the URL of the page the link goes to.

## Iframes

An iframe (inline frame) embeds another webpage or external resource within the current page. Common uses include:

- Embedding maps or videos.
- Displaying another webpage.
- Integrating third-party applications.
- Embedding documents or dashboards.

Basic syntax:

```html
<iframe src="https://example.com" width="600" height="400" title="Example page"></iframe>
```

### Iframe Attributes

| Attribute | Purpose |
| --- | --- |
| `src` | Specifies the URL of the embedded resource. |
| `width` | Defines the iframe width. |
| `height` | Defines the iframe height. |
| `title` | Provides an accessible description. |
| `name` | Gives the iframe a browsing-context name. |
| `loading` | Controls the loading behavior. |
| `allow` | Specifies permitted features. |
| `allowfullscreen` | Allows fullscreen mode. |
| `sandbox` | Applies security restrictions. |
| `referrerpolicy` | Controls the referrer information sent. |

### Embedding a YouTube Video

Replace `VIDEO_ID` with the video's YouTube ID:

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube video player"
  allowfullscreen>
</iframe>
```

### Embedding a Google Map

Replace `GOOGLE_MAPS_EMBED_URL` with the map's embed URL:

```html
<iframe
  src="GOOGLE_MAPS_EMBED_URL"
  width="600"
  height="450"
  style="border: 0;"
  loading="lazy"
  allowfullscreen
  title="Office location">
</iframe>
```

## HTML Entities

HTML entities display reserved characters, special symbols, and characters that may be difficult to type directly. For example, `<` and `>` are used in HTML tag syntax.

| Character | Description |
| --- | --- |
| `&lt;` | Less-than sign (`<`). |
| `&gt;` | Greater-than sign (`>`). |
| `&copy;` | Copyright symbol (`©`). |
| `&reg;` | Registered trademark symbol (`®`). |
| `&#8377;` | Indian rupee symbol (`₹`). |

Use entities to display reserved characters in HTML:

```html
<p>5 &lt; 10</p>
<p>10 &gt; 5</p>
<p>HTML &amp; CSS</p>
```

### Entity Formats

HTML entities can be written using a name, a decimal number, or a hexadecimal number:

1. Named: `&entity_name;`
2. Decimal: `&#entity_number;`
3. Hexadecimal: `&#xhexadecimal_number;`

These examples all display the copyright symbol:

```html
<p>&copy;</p>
<p>&#169;</p>
<p>&#xA9;</p>
```

### Non-Breaking Space

The non-breaking space (`&nbsp;`) prevents a line break between words:

```html
<p>Amit&nbsp;Kumar&nbsp;Mahapatra</p>
```

### Copyright, Trademark, and Other Symbols

```html
<p>&copy; 2026 Amit Portfolio</p>
<p>Brand Name &trade;</p>
<p>Price: &#8377; 1500</p>
<p>Temperature: 30&deg;C</p>
```

### Mathematical Symbols

```html
<p>10 &ne; 20</p>
<p>5 &le; 10</p>
<p>10 &ge; 5</p>
<p>&pi; = 3.14159</p>
```

## Void Elements

Void elements cannot have child elements and do not need a closing tag. They are also called empty elements.

Examples include `<img>`, `<br>`, `<hr>`, and `<input>`:

```html
<img src="profile.jpg" alt="Profile image">
<br>
<hr>
<input type="text">
```

## Conclusion
HTML is the backbone of web development, allowing developers to structure content on the web. Understanding HTML is essential for creating websites and web applications.