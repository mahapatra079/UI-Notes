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

### Iframe - An iframe (Inline Frame) is an HTML element used to embed another webpage or external resource inside the current webpage.

  For example:
        - Embedding Google Maps.
        - Embedding YouTube videos.
        - Displaying another webpage.
        - Integrating third-party applications.
        - Embedding documents or dashboards.

  Syntax - `<iframe src="URL"></iframe>`

  Ex: 
   ```html 
    <iframe
        src="https://example.com"
        width="600"
        height="400">
    </iframe>
   ```         

## Important Attributes of Iframe

      Attribute	            Purpose

      src           	     Specifies the URL of the embedded resource
      width	                 Defines iframe width
      height	             Defines iframe height
      title       	         Provides an accessible description
      name	                 Gives the iframe a browsing-context name
      loading	             Controls loading behavior
      allow	Specifies        permitted features
      allowfullscreen	     Allows fullscreen mode
      sandbox	             Applies security restrictions
      referrerpolicy	     Controls referrer information sent


 3. Embedding YouTube Videos Using Iframe

      ```html  
        <iframe
            width="560"
            height="315"
            src="https://www.youtube.com/embed/VIDEO_ID"
            title="YouTube video player"
            allowfullscreen>
        </iframe>
        ```

      ## Here:
              - width – Video width.
              - height – Video height.
              - src – YouTube embed URL.
              - allowfullscreen – Allows fullscreen playback.
    
 4. Embedding Google Maps - Another common use case is displaying Google Maps inside a website.

    ```html  
        <iframe
            src="GOOGLE_MAPS_EMBED_URL"
            width="600"
            height="450"
            style="border:0;"
            loading="lazy"
            allowfullscreen
            title="Office Location">
        </iframe> 
      ```

## HTML Entities:
   - HTML Entities are special codes used to display reserved characters, special symbols, and characters that are difficult to type directly using a keyboard.

   - For example:

         < – Less than symbol.
         > – Greater than symbol.
         © – Copyright symbol.
         ® – Registered trademark.
         ₹ – Indian Rupee symbol.

   - HTML uses certain characters for its own syntax. For example, `< and >` define HTML tags.

    ex:  
      ```html
        <p>5 &lt; 10</p>
        <p>10 &gt; 5</p>
        <p>HTML &amp; CSS</p>
     ```

   # There are two common ways to represent HTML entities.
      
      1. Named Entity: `&entity_name;`
      2. Numeric Entity:`&#entity_number;`
      3. Hexadecimal Entity:`&#xhexadecimal_number;`

      ex:

         ```html
             <p>&copy;</p>
             <p>&#169;</p>
             <p>&#xA9;</p>
          ```

    # Non-Breaking Space 

       - It creates a space between words that the browser will not use as a line-break opportunity.

       ex: 
            ```html
            <p>Amit&nbsp;Kumar&nbsp;Mahapatra</p>
            ```
    
    # Copyright, Trademark and Other Symbols

       ```html
            <p>&copy; 2026 Amit Portfolio</p>
            <p>Brand Name &trade;</p>   
            <p>Price: &#8377; 1500</p>
            <p>Temperature: 30&deg;C</p>
          ```
    ## Mathematical Symbols

        ```html
            <p>10 &ne; 20</p>
            <p>5 &le; 10</p>
            <p>10 &ge; 5</p>
            <p>&pi; = 3.14159</p>
        ```

### Void Elements: 

    - Void elements are HTML elements that cannot have child elements and do not require a closing tag.

    - They are also commonly called:
        - Empty elements
        - Self-contained elements
        - Void tags    

   example:  
  
    ```html
        <img src="profile.jpg" alt="Profile Image">
        <br>
        <hr>
        <input type="text">
    ```


## Conclusion
HTML is the backbone of web development, allowing developers to structure content on the web. Understanding HTML is essential for creating websites and web applications.